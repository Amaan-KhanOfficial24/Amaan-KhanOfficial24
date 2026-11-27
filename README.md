<p align="center">
  <img src="assets/banner.svg" alt="Aman Khan: from code to airline" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/aman-khan-4337741a0"><img src="https://img.shields.io/badge/LinkedIn-Aman_Khan-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:amankhanofficial24@gmail.com"><img src="https://img.shields.io/badge/Email-amankhanofficial24%40gmail.com-071729?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

**QA Engineer and Product Owner in airline distribution, based in the UAE.** I have five years in airline technology, from L2 travel-tech support on Amadeus, Sabre and Galileo to owning QA and the product backlog for a B2B platform. That platform sells airline tickets across the GCC, the UK and Africa, and I lead three QA sub-teams on it.

This profile is a technical portfolio. It's organised around the four things I bring to an airline or travel-tech team:

| [Airline domain](#1-airline-domain) | [APIs and integrations](#2-apis-and-integrations) | [Product delivery](#3-product-delivery) | [Code](#4-code) |
|---|---|---|---|
| Booking models, fare rules, servicing, IROPS | 16 airlines across GDS, NDC and LCC direct APIs | Requirements to go-live, with UAT and release gates | Working systems that encode airline rules |

---

## 1. Airline domain

**One trip, three booking models.** I build and test booking creation and the full servicing flow (shop, price, book, ticket, void, refund, reissue, ancillaries) in every major format.

```mermaid
flowchart LR
  subgraph LCC["LCC · cart model"]
    L1[Search fares + bundles] --> L2[Cart: seats, bags, SSRs] --> L3[Payment] --> L4[PNR / confirmation] --> L5[Modify · cancel by fare rules]
  end
  subgraph NDC["NDC · ONE Order / Order ID"]
    N1[AirShopping] --> N2[OfferPrice] --> N3[OrderCreate] --> N4[OrderRetrieve] --> N5[OrderChange · OCN · refund]
  end
  subgraph GDS["GDS · PNR model"]
    G1[Availability / fare quote] --> G2[Sell segments + SSRs] --> G3[PNR + stored fare] --> G4[Ticket / EMD] --> G5[Queues · schedule change · reissue]
  end
```

| Booking model | Where I've worked with it |
|---|---|
| **GDS / PNR** | Amadeus · Sabre · Travelport Galileo |
| **NDC Order (ONE Order, Order ID)** | IATA NDC 21.3 offer and order flows, including Order Change Notifications |
| **NDC aggregators** | Amadeus NDC-X · Accelya · TPConnects · Farelogix |
| **Direct NDC airlines** | Emirates · Lufthansa · Oman Air · Gulf Air · EgyptAir · Air Cairo · Singapore Airlines and more |
| **LCC cart model / direct APIs** | flydubai · Air Arabia · Air India Express · SpiceJet · AJet · Mahan Air · flynas · flyadeal and more |

**What I know in depth**

| Area | Topics |
|---|---|
| Reservations and ticketing | PSS · DCS · PNR, ticket and EMD · coupon status · SSRs · fare brands and bundles |
| Fare rules | Change, cancellation, refund and no-show conditions · time windows before and after departure · per-sector vs per-journey charges · zone and direction-based LCC fees |
| Servicing and disruption | IROPS · schedule changes · involuntary refunds and reissues · NDC Order Change Notifications · GDS queue handling |

---

## 2. APIs and integrations

**How I test an airline integration.** Every flow is proven at three levels: the API payload, the database and the screen the agent sees.

```text
1  Contract     request/response against the spec (NDC 21.3 schema, GDS/LCC API docs)
2  Journey      shop → price → book → ticket → void / refund / reissue, plus pre- and post-booking SSRs
3  Data         SQL checks that PNR, ticket, fare and markup match across database, API and UI
4  Change       schedule changes, OCNs and queues applied correctly to the booking
5  Production   the same journey re-verified after the switch to production credentials
```

| Airline | Integration | Status |
|---|---|---|
| Gulf Air (GF) · EgyptAir (MS) · Air Cairo (SM) | NDC 21.3 full flow, including reissue (GF) | Live |
| Emirates (EK) | NDC auto-refund and configuration | Released |
| Singapore Airlines (SQ) | NDC hold and release, baggage | Released |
| Oman Air (WY) · Akasa Air (QP) | NDC configuration, loyalty field validation | Tested |
| flydubai (FZ) · Air Arabia (G9) · flynas (XY) · flyadeal (F3) | LCC direct APIs: quote, bundles, SSRs, PNR, payment | Live |
| Etihad (EY) · Air India Express (IX) · SalamAir (OV) · AirBlue (PA) | API conformance | Conformance |

**Root cause, not just reports.** These are defects I evidenced from payloads and logs and escalated, each confirmed by the airline and taken up for a fix:
- a segment-status sync fault on an NDC connection, where one carrier cancelled its leg while the itinerary still showed as confirmed;
- flight times that changed between OfferPrice and OrderCreate. I also added a check that priced segment times must equal ordered times;
- wrong baggage allowance and disclosures returned during a promotional fare period.

Also in test: GDS auto-queue management, and a **fare rule MCP for Travelport Galileo and Sabre** so AI tools can read GDS fare rules.

---

## 3. Product delivery

| 5 years | 16 airlines | −40% | −30% | 95%+ |
|:---:|:---:|:---:|:---:|:---:|
| in airline technology | integrated and tested | manual regression effort (automated suites in Azure DevOps Pipelines) | average defect fix time | UAT pass rate with business users |

**Release flow I run with three QA sub-teams.** Nothing goes live without clearing every gate, and each fix ships with a regression test.

```mermaid
flowchart LR
  A["Gate 1 · Connector<br/>airline API level"] --> B["Gate 2 · Platform<br/>portal layer"] --> C["Gate 3 · QC<br/>end-to-end journeys"] --> D["Live<br/>monitoring + regression"]
```

**Product ownership:** I own requirements, PRDs and the backlog for the B2B portal, from airline onboarding to go-live. An 87 × 18 airline capability matrix decides where test coverage goes.

<details>
<summary><b>Product concepts I've designed</b></summary>
<br>

These are concepts and requirement sets, not public code.

| Concept | Problem → solution | Stage |
|---|---|---|
| Fare-Drop Monitoring | Fare drops after ticketing are missed money → watch issued GDS tickets and alert OPS when the saving clears AED 200 after reissue charges | Proposed |
| OPS MidOffice Portal | OPS work is buried among confirmed tickets → shared action queues for failed bookings, reissue and SSR requests, plus a manager workload view | Requirements written, demo built |
| AI WhatsApp Lead Generator | Travel enquiries need manual qualifying → AI qualifies them on the Meta WhatsApp Cloud API | In build |

</details>

---

## 4. Code

I write code to turn airline rules into systems that behave correctly when things go wrong.

### [Travel_agent_AI](https://github.com/Amaan-KhanOfficial24/Travel_agent_AI): booking engine with fare-change recovery
A full-stack AI travel agent on the Duffel test API: search, price check, booking, and recovery when the fare changes, disappears or the airline confirms late. A Gemini assistant searches and checks prices through tool calls. A grounding guard blocks any price the tools did not return.

`TypeScript` `Express` `React` `PostgreSQL` `Gemini API` `Duffel API` `Vitest` `Playwright` `GitHub Actions`

The booking is a state machine, and every transition is a conditional update, so two clicks or two servers can never move the same booking:

```ts
const ALLOWED: Record<BookingState, BookingState[]> = {
  REPRICING:         ['ORDERING', 'RECOVERY', 'NEEDS_ATTENTION'],
  ORDERING:          ['TICKETED', 'CONFIRMING', 'RECOVERY', 'FAILED', 'NEEDS_ATTENTION'],
  CONFIRMING:        ['TICKETED', 'NEEDS_ATTENTION'],   // 202 / timeout: look it up, never re-send
  RECOVERY:          ['AWAITING_APPROVAL', 'FAILED', 'NEEDS_ATTENTION'],
  AWAITING_APPROVAL: ['REPRICING', 'CANCELLED', 'FAILED'],
  // ...
};
```

When a fare disappears, the replacement rule is deterministic, never the AI's judgement, because it decides what the customer pays for:

```ts
if (candidate.cabin !== original.cabin) return false;
if (candidate.baggage.checked < original.baggage.checked) return false; // never silently drop bags
// same origin, destination and date, within 3 hours, no extra stops
```

### [Virtual Interlining Engine](https://github.com/Amaan-KhanOfficial24/virtual-interlining-engine): zone-based cheapest-route search
A GDS only shows itineraries that airlines have agreed to sell together, so it misses cheaper trips built from separate LCC tickets, for example SHJ → IST (G9) → BGY (PC) → CDG (FR). This engine collapses the world's airports into 42 routing zones and prunes GCC to Europe down to 6 transit zones. It then runs Dijkstra and Yen's K-shortest paths on a hub fare graph, and rejects any route that breaks MCT plus self-transfer buffers, cross-airport transfer times or transit visa rules.

`Python` `Graph algorithms` `pytest` `GitHub Actions` · My own concept: design, 18-sheet data model and interactive prototypes, with a tested Python reference core.

```text
$ python -m vi_engine AUH LHR
Transit zones searched (6 of 42): Turkey, W. Europe core, Paris metro, Iberia, E. Europe, Italy
1. $240  AUH -> IST -> BUD -> LHR  (G9 $95 + PC $65 + W6 $80)
2. $295  AUH -> LHR  (EY $295)
```

### Fare Rules AI: reissue and refund charges from live airline rules · *private, demo on request*
A personal project, now adopted as a concept by my company to model around its own booking and OPS process. Many LCCs publish fare rules only on their websites, with no refund or reissue API. This agent reads the rules **live from the airline's official site**, reads the ticket copy, and calculates charges by fare type, sector, travel date and passenger count.

**Design principle: AI reads, code calculates.** Gemini extracts the rule windows as structured JSON. A plain calculator applies them, quotes the airline sentence behind every amount, and states a reason whenever a manual check is needed.

`JavaScript` `Gemini API (URL context)` `SheetJS`

**Languages and tools**

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,java,cs,php,cpp,py&theme=dark" alt="TypeScript, JavaScript, Java, C#, PHP, C++, Python">
  <br>
  <img src="https://skillicons.dev/icons?i=nodejs,react,postgres,docker,githubactions,azure,aws,postman&theme=dark" alt="Node.js, React, PostgreSQL, Docker, GitHub Actions, Azure, AWS, Postman">
</p>

SQL · REST · SOAP/XML · Azure DevOps · JIRA · Agile/Scrum

---

## Certifications

<p align="center">
  <img src="assets/certs/pspo-1.png" alt="Professional Scrum Product Owner I (PSPO I)" height="96">&nbsp;
  <img src="assets/certs/azure-devops-engineer-expert.png" alt="DevOps Engineer Expert" height="96">&nbsp;
  <img src="assets/certs/azure-developer-associate.png" alt="Azure Developer Associate" height="96">&nbsp;
  <img src="assets/certs/azure-ai-engineer-associate.png" alt="Azure AI Engineer Associate" height="96">&nbsp;
  <img src="assets/certs/ai-fluency.png" alt="AI Fluency: Framework & Foundations" height="96">&nbsp;
  <img src="assets/certs/ai-skills-passport.png" alt="AI Skills Passport" height="96">&nbsp;
</p>

<table>
  <tr><th>Certification</th><th>Issuer</th><th>Year</th></tr>
  <tr><td><a href="https://scrum.org/certificates/1296297">Professional Scrum Product Owner I (PSPO I)</a></td><td>Scrum.org</td><td>2026</td></tr>
  <tr><td>DevOps Engineer Expert</td><td>Microsoft</td><td>2025</td></tr>
  <tr><td>Azure Developer Associate</td><td>Microsoft</td><td>2025</td></tr>
  <tr><td>Azure AI Engineer Associate</td><td>Microsoft</td><td>2025</td></tr>
  <tr><td><a href="https://anthropic.skilljar.com/ai-fluency-framework-foundations">AI Fluency: Framework &amp; Foundations</a></td><td>Anthropic Education</td><td>2026</td></tr>
  <tr><td>AI Skills Passport</td><td>Microsoft Elevate with EY</td><td>2026</td></tr>
</table>

## Connect

**Open to:** QA Engineer, Product Owner and Product Analyst roles in airline and travel technology.

Reach me on [LinkedIn](https://www.linkedin.com/in/aman-khan-4337741a0) or by [email](mailto:amankhanofficial24@gmail.com).
