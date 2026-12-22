# AI Agent for End-of-Life Parts Inventory Risk

<sub>**English** · [한국어](eol-inventory-agent.md)</sub>

When an appliance model is discontinued, the parts used only by that model are left over as inventory. This agent estimates the expected loss, finds the lowest-loss combination when department plans conflict, and asks the person in charge to approve it.

| | |
|---|---|
| **Program · Period** | LG Electronics AX School · 2026.11 – 2026.12 |
| **Role** | Lead of a 6-person team. Data analysis, the purchasing/materials agent, the overall n8n build, the proposal and presentation |
| **Stack** | n8n, Gemini, Python (pandas), Microsoft Teams, Google Sheets |
| **Data** | Course dataset: 9 models, 53 parts, a 26-week production plan |

## Results

- Estimated the expected loss at **KRW 957M**. Parts used by several models had been counted once per model; counting each part once corrected **KRW 377M** of double counting.
- Found a path to cut the loss by **about KRW 500M**.

| Action | Loss reduced | Status |
|---|---:|---|
| Register substitute parts (3 pairs) | KRW 128M | Applied |
| Cancel cancellable orders (11) | KRW 151M | Estimate, awaiting approval |
| Negotiate non-cancellable orders (3) | KRW 219M | Estimate, awaiting supplier agreement |

## Why a coordination agent

When several departments propose actions on the same part, the order matters. Applying substitute parts first shrinks the orders to cancel from 14 (KRW 231M) to 11 (KRW 151M). Doing extra production and order cuts together would leave 900 PCBs and 1,500 drums short.

```mermaid
flowchart TD
    A[Data checks and loss calculation] --> B[Substitute-part agent]
    A --> C[Purchasing/materials agent]
    A --> D[Production agent]
    B --> E[Coordination agent]
    C --> E
    D --> E
    E --> F{Approval by the person in charge}
    F -->|Approved| G[Record the result]
    F -->|Rejected, up to 3 times| E
```

- **Code** computes amounts, part shortages, and net savings.
- **The LLM** classifies orders, finds substitute-part candidates, and drafts negotiation proposals.
- **People** approve, reject, or edit quantities. No action runs without approval.

## Screens

<sub>The screens are in Korean.</sub>

The purchasing negotiation review card shows each order's reduction target, net savings, and days left.

<img src="../images/eol_negotiation.png" width="560" alt="Purchasing negotiation review card showing the reduction target, net savings, and due date for 3 orders">

The extra-production approval form warns about risks before approval, such as dipping into the parts reserved for after-sales service.

<img src="../images/eol_production.png" width="420" alt="Extra-production approval form with savings, production schedule, risk warnings, and approve or reject options">

## Limitations

The amounts are estimates computed from the course dataset, not realized savings. Supplier agreement, spare line capacity, and sellable volume still need confirmation from the people in charge.
