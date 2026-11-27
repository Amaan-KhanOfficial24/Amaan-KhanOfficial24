<p align="center">
  <img src="assets/banner.svg" alt="Aman Khan: from code to airline" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/aman-khan-4337741a0"><img src="https://img.shields.io/badge/LinkedIn-Aman_Khan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:amankhanofficial24@gmail.com"><img src="https://img.shields.io/badge/Email-amankhanofficial24-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Based_in-UAE-071729?style=for-the-badge&labelColor=d6ad68" alt="Based in UAE">
  <img src="https://img.shields.io/badge/Status-Open_to_opportunities-2ea44f?style=for-the-badge" alt="Open to opportunities">
</p>

<h3 align="center">QA Lead · Product Owner · Product Analyst · Airline distribution</h3>

<p align="center">
I turn GDS, NDC and low-cost carrier APIs into bookings that fly, and I prove where the fault is when they don't.
</p>

---

## ✈️ Boarding pass

```text
PASSENGER   KHAN / AMAN MR            FROM   DXB  Dubai
ROLE        QA Lead · Product Owner   TO     NXT  Your team
CLASS       Airline technology        SEAT   QA · PO
EXPERIENCE  5 years                   STATUS CLEARED FOR BOARDING
```

I've spent 5 years in airline technology. I started in L2 travel-tech support (booking, ticketing, pricing and schedule-change issues on Amadeus, Sabre and Galileo). Today I lead QA and own the product backlog for a B2B platform that sells airline tickets across the **GCC, the UK and Africa**.

I take airline integrations from onboarding to go-live: requirements, API testing, database validation and UAT. I work root causes with developers and airline tech teams, and I own the release sign-off. Lately I've been building **AI tools** that remove the manual work from travel operations.

---

## 📊 By the numbers

<p align="center">
  <img src="https://img.shields.io/badge/5-years_in_airline_tech-071729?style=for-the-badge&labelColor=d6ad68" alt="5 years">
  <img src="https://img.shields.io/badge/16-airlines_integrated_%26_tested-071729?style=for-the-badge&labelColor=d6ad68" alt="16 airlines">
  <img src="https://img.shields.io/badge/6-GDS_%26_NDC_platforms-071729?style=for-the-badge&labelColor=d6ad68" alt="6 platforms">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/−40%25-manual_regression_effort-071729?style=for-the-badge&labelColor=d6ad68" alt="-40% regression effort">
  <img src="https://img.shields.io/badge/−30%25-average_defect_fix_time-071729?style=for-the-badge&labelColor=d6ad68" alt="-30% defect fix time">
  <img src="https://img.shields.io/badge/95%25+-UAT_pass_rate-071729?style=for-the-badge&labelColor=d6ad68" alt="95%+ UAT pass rate">
  <img src="https://img.shields.io/badge/87×18-airline_capability_matrix-071729?style=for-the-badge&labelColor=d6ad68" alt="87x18 capability matrix">
</p>

---

## 🛫 Departures: airline integrations

| Flight | Airline | Integration | Status |
|:---:|---|---|:---:|
| **GF** | Gulf Air | NDC 21.3 full flow · reissue | 🟢 GO-LIVE |
| **MS** | EgyptAir | NDC 21.3 full flow | 🟢 GO-LIVE |
| **SM** | Air Cairo | NDC 21.3 full flow | 🟢 GO-LIVE |
| **EK** | Emirates | NDC auto-refund · configuration | 🔵 RELEASED |
| **SQ** | Singapore Airlines | NDC hold and release · baggage | 🔵 RELEASED |
| **RX** | Riyadh Air | NDC end to end · corporate code | 🟡 PILOT |
| **WY** | Oman Air | NDC configuration · loyalty fields | ✅ TESTED |
| **FZ** | flydubai `LCC` | Direct API: quote, cart, PNR, payment | 🟢 LIVE |
| **G9** | Air Arabia `LCC` | API bundles and SSRs | 🟢 LIVE |
| **XY** | flynas `LCC` | Direct API · booking flow | 🟢 LIVE |
| **F3** | flyadeal `LCC` | Direct API · booking flow | 🟢 LIVE |
| **QP** | Akasa Air `LCC` | Loyalty field validation | ✅ VALIDATED |
| **EY** | Etihad | API conformance | ⚪ CONFORMANCE |
| **IX** | Air India Express `LCC` | API conformance | ⚪ CONFORMANCE |
| **OV** | SalamAir `LCC` | API conformance | ⚪ CONFORMANCE |
| **PA** | AirBlue `LCC` | API conformance | ⚪ CONFORMANCE |

**Platforms:** Amadeus · Sabre · Travelport Galileo (GDS) · Accelya · TPConnects (NDC aggregators) · Farelogix (NDC)

---

## 📣 Attention please: currently boarding

> **🟡 Riyadh Air NDC: pilot agent.** One of the first people to test Riyadh Air's NDC booking API end to end (shop → price → create order → void → refund → reissue). Now testing the RX corporate code integration as a pilot agency.

| In test | What I verify |
|---|---|
| **PNR journey verification** | Pre-SSR, post-SSR, refund and reissue on the same PNR, first in test and again on production credentials. PNR, ticket and SSR data must match at every step. |
| **NDC Order Change Notifications** | The OCN is received, matched to the right order, and changed flights, times and statuses are applied so our booking matches the airline's order. |
| **GDS auto-queue management** | Queued bookings are picked up automatically and routed to the right action, with nothing missed or processed twice. |
| **Fare rule MCP: Galileo & Sabre** | Part of integrating a fare rule MCP so AI tools can read GDS fare rules. I check that change, refund and no-show conditions match the GDS. |

<details>
<summary><b>📨 Airline notices: defects I found, evidenced and escalated</b></summary>
<br>

**EK + FZ connection via Emirates NDC: critical, fix confirmed by the airline**
On an EK + FZ connection, EK kept the itinerary confirmed while flydubai had moved its leg to UC and cancelled it. The passenger flew leg 1 and was denied boarding on leg 2. I proved nothing had changed on our side after booking, compared segment status on both carriers from the logs, and raised it with the airline. The airline confirmed a sync issue on NDC connections and gave a fix date.

**Etihad NDC: flight times changed between OfferPrice and OrderCreate (high, raised with the airline)**
Same flight, same date, but the times priced weren't the times in the created order. I isolated the shift to the airline's OrderCreate response and sent both payloads with logs. I also added a check that priced segment times must equal ordered times.

**Air Cairo NDC via TPConnects: wrong baggage during a promo fare (high, taken up for a fix)**
During a promotion the API returned the wrong baggage allowance and disclosures. I compared them with the airline's published promo rules and escalated through TPConnects. The airline confirmed the issue and took it up for a fix.

</details>

---

## 🛠️ Systems on board

| | |
|---|---|
| 🔌 **API testing** | REST and SOAP in Postman, the full IATA NDC 21.3 flow (AirShopping → OfferPrice → OrderCreate → OrderRetrieve → OrderChange), GDS and LCC APIs |
| 🗄️ **Database validation** | SQL that proves booking, PNR, ticket, fare and markup data match across the database, API and screen |
| 🐞 **Root cause, not just reports** | Triage in Azure DevOps and JIRA; I work the cause through with developers and airline tech teams |
| 🔁 **After the booking** | Schedule changes and IROPS, order change notifications, voids, refunds and reissues as airlines send them |
| 📋 **Product ownership** | Requirements, PRDs and backlog for the B2B portal, from airline onboarding to go-live |
| 🧭 **Strategy and UAT** | Release test plans, UAT with business users, and leading three QA sub-teams |

### 🛬 Flight profile: my release flow

```text
 TAXI · GATE 01        TAKE-OFF · GATE 02       CLIMB · GATE 03        CRUISE · CLEARED
 ┌─────────────┐       ┌─────────────┐          ┌─────────────┐        ┌─────────────┐
 │  Connector  │ ────▶ │  Platform   │  ─────▶  │ QC end to   │ ─────▶ │    Live     │
 │ API level   │       │ portal layer│          │ end journeys│        │ + regression│
 └─────────────┘       └─────────────┘          └─────────────┘        └─────────────┘
```
Nothing goes live without clearing every gate. Each fix ships with a regression test.

---

## 🧳 Baggage manifest: skills and tools

**Testing**
`Manual & functional` `Regression` `Integration` `End-to-end` `UAT` `Test plans` `Defect triage` `Root cause analysis`

**APIs and data**
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=databricks&logoColor=white)
![REST](https://img.shields.io/badge/REST-071729?style=flat)
![SOAP/XML](https://img.shields.io/badge/SOAP_/_XML-071729?style=flat)
![IATA NDC 21.3](https://img.shields.io/badge/IATA_NDC-21.3-d6ad68?style=flat&labelColor=071729)
![Amadeus](https://img.shields.io/badge/Amadeus-1B69B6?style=flat)
![Sabre](https://img.shields.io/badge/Sabre-E50000?style=flat)
![Travelport](https://img.shields.io/badge/Travelport_Galileo-5A2D82?style=flat)

**Airline domain**
`PSS` `DCS` `IROPS` `PNR · ticket · EMD` `Coupon status` `SSRs` `Fare brands` `Fare rules` `Reissue & refund` `Schedule changes` `NDC OCN` `Queue management`

**Delivery, cloud and AI**
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat&logo=azuredevops&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat&logo=jira&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Scrum](https://img.shields.io/badge/Agile_/_Scrum-009FDA?style=flat&logo=scrumalliance&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![Python](https://img.shields.io/badge/Python_reports-3776AB?style=flat&logo=python&logoColor=white)

**Languages**
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)

---

## 📒 Flight log: what I've built

### 🤖 AI Fare Rules Agent: personal project *(code private, demo on request)*

Many low-cost carriers have no API for reissue, refund or fare rules, so every change or refund question becomes an email to the OPS team. This agent puts the fare rules and the change and refund charges straight onto the booking.

| ~70% | Up to ~70% | Portal, not email |
|:---:|:---:|:---:|
| of our LCC airlines have no reissue or refund API; the agent covers them | fewer OPS emails during mass disruption or spikes in OPS work | agents see the rules and charges directly on the B2B portal |

1. Reads the booking: airline, fare type or fare basis, route, dates and passengers.
2. Reads that airline's fare rules live from its official website or fare-rule documents.
3. AI extracts the change, cancellation, refund and no-show conditions and stores them against the booking once the ticket is issued.
4. Plain code calculates the charges for the sector, date and passenger count, and quotes the airline rule behind every amount.

`JavaScript` `Gemini API` `URL context` · *AI reads, code calculates.*

<details>
<summary><b>More from the flight log</b></summary>
<br>

| Log | Project | What it does | Status |
|:---:|---|---|---|
| 02 | **Zone-Based Cheap Route Finder** | Finds cheaper itineraries by combining separate one-way fares across airlines and providers (virtual interlining). Fares are pre-cached by zone, and combinations are built through hubs within minimum connecting time rules. | Full design shared with dev team: 18-sheet master data workbook, wireframes, interactive "search engine X-ray" demo |
| 03 | **Fare-Drop Monitoring** | Watches issued GDS tickets for price drops on the same airline, route and baggage, and alerts OPS when the saving still clears AED 200 after reissue charges | Concept proposed |
| 04 | [**AI Travel Agent**](https://github.com/Amaan-KhanOfficial24/Travel_agent_AI) | Books flights from a plain-language request: search → quote → revalidate → book → recover if the fare changes → approve → pay → ticket | Working TypeScript prototype on sandbox APIs |
| 05 | **OPS MidOffice Portal Revamp** | A cleaner admin portal for the B2B operations desk, with shared action queues separate from void and refund, plus a manager workload view across regions | Requirements written, demo built |
| 06 | **AI WhatsApp Lead Generator** | Qualifies inbound WhatsApp enquiries and messages opted-in contacts on the Meta WhatsApp Cloud API | In build |

</details>

---

## 🎫 Travel documents: certifications

| | Certification | Issuer | Earned |
|:---:|---|---|---|
| 🏅 | [Professional Scrum Product Owner I (PSPO I)](https://scrum.org/certificates/1296297) | Scrum.org | Feb 2026 |
| 🏅 | DevOps Engineer Expert | Microsoft | Sep 2025 |
| 🏅 | Azure Developer Associate | Microsoft | Sep 2025 |
| 🏅 | Azure AI Engineer Associate | Microsoft | Aug 2025 |
| 🎓 | [AI Fluency: Framework & Foundations](https://anthropic.skilljar.com/ai-fluency-framework-foundations) | Anthropic Education | 2026 |
| 🎓 | AI Skills Passport | Microsoft Elevate with EY | 2026 |

---

<p align="center">
  <b><i>Every journey takes you somewhere new.</i></b><br><br>
  <a href="https://www.linkedin.com/in/aman-khan-4337741a0"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn"></a>
  <a href="mailto:amankhanofficial24@gmail.com"><img src="https://img.shields.io/badge/Get_in_touch-d6ad68?style=for-the-badge&logo=maildotru&logoColor=071729" alt="Email me"></a>
</p>

<p align="center"><sub>ARRIVALS · AK 2026 · DXB · BELT 06 · ALL BAGS DELIVERED</sub></p>
