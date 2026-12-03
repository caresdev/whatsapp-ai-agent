# WhatsApp AI Support Agent

An AI agent that answers customers and takes orders on WhatsApp for a
family-run food business. It runs on self-hosted n8n, the WhatsApp Business
Cloud API, Google Sheets and the Claude API.

This repo tells the story of the project as a case study and grows with a new
release at each milestone. The [changelog](CHANGELOG.md) lists them.

**Status:** Phase 1 of 6. The infrastructure is live and the agent is next. No
customer talks to it yet.

## The problem

The business is based in southern Brazil and makes
traditional Brazilian pastries, and it is just as well known among vegans for
its vegan line. The owner runs production and also answers every customer
message.

Orders come from two places. About 70% arrive through iFood, a delivery
marketplace that keeps a commission of roughly a quarter of each order. Prices
on iFood have to absorb that commission for the business to make a profit.
The other 30% come over WhatsApp, where the same order costs less, both
because there is no commission and to encourage customers to order directly.
Every order that moves from iFood to WhatsApp is better for the customer and
for the business.

WhatsApp is also where sales get lost:

- **Messages go unanswered.** Questions arrive while the owner is producing. A
  slow reply, or none, often means the customer orders somewhere else.
- **Answering stops production.** Every reply means leaving the kitchen work.
- **Support is improvised.** The owner is a cook, not a trained support agent,
  so replies vary in tone and detail.

The volume is small, 20 to 40 messages a week, but it increases when time is
shortest: weekends, the days before holidays and all of December, with
vacations and year-end parties.

## The goal

Grow the share of orders that come through WhatsApp, and take routine support
off the owner. The long-term aim is to leave iFood once WhatsApp and the
business's own website can carry the volume.

Success means:

- Customers are happy with the food, the support and how easy it is to order.
- More orders come through WhatsApp instead of iFood.
- The owner answers only what needs her, and no message goes unanswered.

## Where the agent fits

Many customers already build their order on the business's website. They pick
items from a digital menu, enter their name, address and payment method at
checkout, and the site opens WhatsApp with the order written out. The owner
then confirms the delivery fee for that address by hand. Other customers write
in free form: hours, ingredients, vegan options, what is available today.

The agent takes over the WhatsApp side. It will:

- answer questions about the menu, hours, delivery and payment
- take a website order or a free-form one through to confirmation
- read the menu live from a spreadsheet the owner already edits, so a price
  change reaches the agent at once
- alert the owner to each new order, with buttons she can tap instead of
  commands she has to type
- hand the conversation to the owner when it can't help, and never guess a
  price or an allergen

## Constraints

- **The owner works in a spreadsheet and WhatsApp.** Anything she maintains has
  to live in one of them, and anything she reads has to be in Portuguese.
- **Low volume.** At 40 messages a week, a queue or a cluster would cost more
  than it saves. The whole stack runs on one VPS.
- **Wrong is worse than slow.** A wrong price or a missed allergen costs more
  than a late reply, so the agent escalates those instead of improvising.
- **One engineer builds and runs it.** Every part has to be something one
  person can operate and debug.
- **Orders hold personal data.** Names, phone numbers and addresses decide who
  gets access to what.

## Architecture

```mermaid
flowchart TB
    customer["Customer<br/>WhatsApp"]
    owner["Owner<br/>WhatsApp"]
    meta["WhatsApp Business Cloud API<br/>Meta"]

    subgraph vps["VPS - Docker"]
        traefik["Traefik<br/>TLS, Let's Encrypt"]

        subgraph n8n["n8n"]
            webhook["Webhook<br/>verify signature<br/>dedupe"]
            agent["AI Agent<br/>tool use"]
            memory[("Conversation memory")]
            send["Send Message<br/>Graph API"]
        end

        qdrant[("Vector store<br/>Phase 4")]
    end

    llm["LLM provider"]
    sheets[("Google Sheets<br/>menu, settings, orders")]

    customer -->|message| meta
    meta -->|webhook POST| traefik
    traefik --> webhook
    webhook --> agent
    agent <--> memory
    agent --> llm
    agent -->|read menu, write order| sheets
    agent -.->|semantic search| qdrant
    agent --> send
    send -->|outbound reply| meta
    meta -->|reply| customer
    meta -->|order alerts| owner

    classDef external fill:#f1f5f9,stroke:#94a3b8,color:#0f172a
    classDef phase4 fill:#faf5ff,stroke:#a78bfa,stroke-dasharray:5 4,color:#5b21b6
    class customer,owner,meta,llm,sheets external
    class qdrant phase4
```

How one message travels:

1. A customer writes on WhatsApp, and Meta's Cloud API delivers the message to
   the VPS as a webhook.
2. Traefik terminates TLS and passes the request to n8n.
3. The request's signature is verified, so only Meta can trigger the agent.
   Events already seen are then dropped, because Meta can deliver the same
   event more than once.
4. The agent loads the conversation so far, reads what it needs from the
   spreadsheet and calls the model.
5. The reply goes back through the Cloud API. A finished order becomes a row in
   the orders tab and an alert to the owner.

Steps 4 and 5 are Phases 2 and 3. The model provider is Anthropic by default
and stays swappable.

The spreadsheet has three tabs: menu, settings and orders. Hours, delivery
areas and payment methods are rows in settings, so the owner changes them
without anyone touching the prompt. Phase 4 adds a vector store for answers
that are paragraphs rather than values, such as ingredient details and
policies.

## Key decisions

Each decision has a short record in [`docs/decisions/`](docs/decisions/).

| Decision | In one line |
| --- | --- |
| [n8n over a custom service](docs/decisions/0001-n8n-over-a-custom-service.md) | Built-in nodes and one container to host, at the cost of noisier diffs |
| [Portuguese-only system prompt](docs/decisions/0002-portuguese-only-system-prompt.md) | Mixed-language prompts leaked English into replies, and the owner can read it |
| [Hybrid data in two stages](docs/decisions/0003-hybrid-data-in-two-stages.md) | Spreadsheet reads get every price right; semantic search waits until the prose needs it |
| [Wholesale re-indexing](docs/decisions/0004-wholesale-re-indexing.md) | Under 100 chunks, incremental sync buys nothing |
| [One spreadsheet, three tabs](docs/decisions/0005-one-spreadsheet-three-tabs.md) | One share to grant, one restore point, one bookmark for the owner |
| [Traefik terminates TLS](docs/decisions/0006-traefik-terminates-tls.md) | One process owns the certificate, in exchange for config mistakes that fail silently |

## Security

The webhook is the one part of the system anyone on the internet can reach, so
everything that arrives there is treated as hostile until its signature
checks out. Around it:

- Secrets are scanned on every commit and over the full history in CI.
- Container images are pinned and scanned for known vulnerabilities, and
  upgrades go to releases that have been out for at least two weeks.

[`docs/security.md`](docs/security.md) lists the problems found and fixed.

## Lessons so far

1. **Pinning an image without scanning it freezes its vulnerabilities in
   place.** The first image scan found critical vulnerabilities in both pinned
   images. Pins now come with a scan in CI, and an upgrade waits two weeks
   after a release, so a broken one has time to surface.
2. **Configuration that fails silently needs a reviewer.** Traefik ignores
   label keys it doesn't know and logs only errors by default. Two options
   removed in Traefik v3 sat in the compose file doing nothing until a review
   caught them. Each upgrade now reads the labels against the migration notes.
3. **A dedupe key needs more than the message ID.** A message's delivery
   statuses (sent, delivered, read) carry the same ID as the message. Keying
   on the ID alone would drop two of the three, so the key combines the event
   type, the ID and the status.
4. **Write the prompt in the customer's language.** Early prototypes with
   mixed-language prompts sometimes answered in English. A Portuguese prompt
   fixed that, and the owner can read it.
5. **Ship the simple data path first.** A menu of 15 to 20 items fits in the
   model's context, so reading the spreadsheet directly gets every price right.
   Adding retrieval now would mean debugging its quality while the conversation
   itself is still unproven.

## Roadmap

| Phase | Scope | State |
| --- | --- | --- |
| 1 | Data model, n8n on a VPS, WhatsApp Cloud API | In progress |
| 2 | Conversational agent | Planned |
| 3 | Ordering flow, owner alerts | Planned |
| 4 | Vector store and knowledge ingestion | Planned |
| 5 | Marketing and scheduled broadcasts | Planned |
| 6 | Monitoring and iteration | Planned |

This repo grows with it:

- **Next:** a `blueprint/` folder with the compose file and the webhook
  workflow, plus the decisions behind them.
- **Phase 2:** the agent workflow, a skeleton of the system prompt and the
  first conversation results.
- **Evaluation:** the golden test set, its results and the model choice in
  `docs/evals.md`.

## Stack

n8n (self-hosted, Docker) · Traefik · WhatsApp Business Cloud API · Google
Sheets · Claude by Anthropic, swappable · Qdrant (Phase 4) · gitleaks and
Trivy in GitHub Actions

## About

Built by Gleici Pereira. [LinkedIn](https://www.linkedin.com/in/gleicipereira/)

## License

[MIT](LICENSE)
