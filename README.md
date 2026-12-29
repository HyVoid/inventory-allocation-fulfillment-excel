# Multi-Location Inventory Allocation & Order Fulfillment Excel Template (ATP & Procurement Calculator)

<img width="1920" height="833" alt="image" src="https://github.com/user-attachments/assets/1379f571-ef41-486b-9c87-e6dc5cb96b2e" />

![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Format](https://img.shields.io/badge/Format-Excel%20(.xlsx)%20%2B%20Browser%20Trial-217346.svg)
![Category](https://img.shields.io/badge/Tool-Supply%20Chain%20%26%20ATP%20Planning-2251FF.svg)

A **Multi-Location Inventory Allocation, Available-to-Promise (ATP) Calculator, and Order Fulfillment Planning Excel Template (`.xlsx`)** built for supply chain planners, inventory analysts, order management coordinators, and multi-warehouse distributors. It reconciles physical on-hand stock, active commitments and quote reservations, in-transit containers, and open purchase orders (POs) across a 5-tier sourcing hierarchy—evaluating line-level On-Time In-Full (OTIF) delivery feasibility and calculating MOQ- and pack-size-adjusted net procurement requirements inside a single offline workbook.

**Try the workflow:** [Open the Interactive Browser Trial Experience](https://hyvoid.github.io/inventory-allocation-fulfillment-excel/). Explore a representative multi-warehouse sourcing, ATP, and split-fulfillment workflow in your browser. This browser trial demonstrates the core problem-solving process; it does not include the full 14-worksheet Excel architecture, persistent reservation ledger, bulk ERP CSV/XLSX ingestion, or complete pre-flight audit validation layer.

**Use the Excel workbench:** [Get the Multi-Location Inventory Allocation & Order Fulfillment Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/gxemem?utm_source=github&utm_medium=GitHub%20README). Run recurring S&OP and DRP cycles locally on your own ERP/WMS exports, maintain persistent stock reservations, and keep auditable fulfillment and purchasing plans offline.

---

## Browser Demo vs. Excel Workbook at a Glance

The **Browser Demo** (hosted via GitHub Pages) is a lightweight trial experience that walks through the multi-tier sourcing hierarchy and delivery feasibility logic so you can understand how the model evaluates supply before adopting the spreadsheet. The **Excel Workbook (`.xlsx`)** is the complete offline operational tool spanning **14 structured worksheets** (`00_Config_Params` through `13_Audit_Validation`) across configuration, operational intake, allocation calculation, and audit controls.

| Capability / Component | Browser Demo (Trial Experience) | Excel Workbook (`.xlsx`) |
| :--- | :---: | :---: |
| **Best For** | Exploring the 5-tier sourcing logic and OTIF feasibility rules interactively | Running recurring ERP/WMS order fulfillment, ATP, and net procurement planning locally |
| **Access & Format** | Free browser walkthrough (no installation or signup required) | Local Microsoft Excel `.xlsx` workbook (available via [Theseus Workshop](https://theseusworkshop.com/l/gxemem?utm_source=github&utm_medium=GitHub%20README)) |
| **Privacy & Offline Use** | Runs in a web browser; use synthetic test records only | Runs fully offline on your local drive; orders, stock snapshots, and supplier POs stay in your own files |
| **Save & Recurring S&OP Archiving** | Session-based trial only | Save unlimited local planning snapshots and support up to ~50,000 rows per detail sheet |
| **Configurable Network & ATP Rules** | Representative parameter view | Dedicated `00_Config_Params` sheet governing Central DC, transfer radius, protection floors, buffers, MOQ, and pack rounding |
| **Multi-Location Master & Distance Data** | Simplified sample network | Dedicated `01_Item_Master`, `02_Locations_Distance`, and `03_Vendors_Leadtime` reference tables |
| **PO-to-In-Transit Deduplication** | Simplified pipeline preview | Composite `PO_Number\|PO_Line_ID` matching reconciling `06_PO_Pipeline` against `07_In_Transit_OTW` in `08_Supply_Ledger` |
| **Persistent Quote & VIP Reservations** | — | Dedicated `09_Reservations_Ledger` ring-fencing Supply UIDs with `Active` status tracking and expiration rules |
| **5-Tier Split Allocation & EDD Engine** | Representative sourcing simulation | Full `10_Allocation_Engine` and `11_WhatIf_Fulfillment` evaluating quantity, split transfers, transfer lead times, and delay days |
| **MOQ & Pack-Size Net Procurement** | Basic shortage output | Dedicated `12_Procurement_Summary` calculating net deficits, MOQ/pack-rounded order quantities, and suggested PO release dates |
| **Pre-Flight Data & Over-Allocation Audit** | — | Dedicated `13_Audit_Validation` circuit breaker catching missing SKUs, orphaned shipments, expired holds, and over-reservations |

*Note: Current pricing, licensing, and delivery details for the Excel workbook are listed on the [official product page](https://theseusworkshop.com/l/gxemem?utm_source=github&utm_medium=GitHub%20README).*

---

## What It Helps You Track

In multi-warehouse distribution, physical stock counts rarely match what can actually be promised and delivered on time. This workbook resolves six recurring **Distributed Order Management (DOM)** and **Distribution Requirements Planning (DRP)** bottlenecks:

| User Question / Supply Chain Pain Point | What the Workbook Handles | Result or Decision Supported |
| :--- | :--- | :--- |
| **Can we deliver this customer order On-Time In-Full (OTIF)?** | Evaluates requested delivery dates against stock readiness dates, inter-warehouse transfer times, and customs/replenishment buffers in `10_Allocation_Engine`. | Outputs line-level fulfillment status (`Full & On-Time`, `Late`, `Partial`, `Shortage`, `Quote Pending`), estimated delivery date (EDD), and delay days in `11_WhatIf_Fulfillment`. |
| **Which warehouse or pipeline tier should fulfill each order line?** | Cascades unfulfilled demand through a configurable 5-tier hierarchy (`Local` $\rightarrow$ `Nearby` $\rightarrow$ `Central DC` $\rightarrow$ `In-Transit` $\rightarrow$ `Open PO`) with split-shipment support. | Prevents premature external purchasing while nearby stores within transfer radius or the Central DC hold allocatable stock. |
| **How much physical stock is truly Available-to-Promise (ATP)?** | Deducts existing commitments, active ledger reservations, safety stock, and forecast protection from physical on-hand inventory (`05_Inv_On_Hand` & `08_Supply_Ledger`). | Eliminates double-booking and short-picks by exposing only net allocatable stock to new demand. |
| **Are we double-counting in-transit containers and open POs?** | Matches `07_In_Transit_OTW` shipment records to originating `06_PO_Pipeline` lines via composite PO-line keys inside `08_Supply_Ledger`. | Computes true **Net Pending PO Qty** so factory pipeline supply is never counted twice. |
| **How much do we genuinely need to buy—and when?** | Feeds post-allocation net deficits into `12_Procurement_Summary`, applying vendor lead times, MOQ multipliers, and optional upward pack-size rounding. | Prevents panic buying on gross demand and outputs SKU-level purchase quantities and latest PO release dates. |
| **Are ERP export errors or expired stock holds corrupting our plan?** | Runs pre-flight exception checks across master data, PO/shipment keys, reservation status, and supply balances in `13_Audit_Validation`. | Flags missing SKUs/locations, orphaned containers, expired quote holds, and over-reserved batches before execution. |

---

## Quick Start Workflow

The workbook runs as a repeatable **DOM and DRP planning cycle** across four stages:

### Step 1: Configure Network Topology & Governance Rules (`00_Config_Params` & `01`–`03` Master Sheets)
Set your central parameters in `00_Config_Params`—Central Distribution Center (DC) code, nearby-location transfer radius, safety-stock and forecast protection rules, quote reservation validity days, transfer and customs buffers, pack-size rounding switch (`B11`), and MOQ multiplier (`B12`). Populate your item master (`01_Item_Master`), inter-site distance and transit matrix (`02_Locations_Distance`), and vendor lead times (`03_Vendors_Leadtime`).

### Step 2: Import ERP Demand, Inventory & Inbound Pipeline Snapshots (`04`–`07` Operational Sheets)
Export CSV/XLSX tables from your ERP, accounting, or WMS platform (e.g., NetSuite, SAP Business One, Dynamics 365, Fishbowl, Cin7) and paste values into the designated input areas—preserving column headers and formula columns:
- **`04_Sales_Demand`:** Open sales orders and quotes, destination locations, requested quantities, and requested delivery dates.
- **`05_Inv_On_Hand`:** Physical stock snapshots and committed quantities by SKU and location.
- **`06_PO_Pipeline`:** Open purchase-order lines and remaining open quantities.
- **`07_In_Transit_OTW`:** Live shipment/container manifests linked to originating PO-line keys with expected arrival dates.

### Step 3: Run Pre-Flight Audit & Review Fulfillment and Procurement (`13_Audit_Validation`, `11_WhatIf_Fulfillment`, `12_Procurement_Summary`)
Ensure Excel calculation is set to **Automatic** (or press `Ctrl + Alt + F9` for a full recalculation), then review outputs in sequence:
1. **Audit First (`13_Audit_Validation`):** Clear critical exceptions (unmapped SKUs, invalid locations, orphaned shipments, expired holds, over-reservations) before trusting downstream numbers.
2. **Review Line-Level Feasibility (`11_WhatIf_Fulfillment`):** Inspect allocated quantities, primary supply sources, split-shipment flags, estimated delivery dates, and unmet shortages.
3. **Review Net Purchasing (`12_Procurement_Summary`):** Evaluate net uncovered deficits, preferred suppliers, MOQ/pack-adjusted order quantities, and suggested PO release dates.

### Step 4: Lock Hard Reservations & Confirm External Execution (`09_Reservations_Ledger`)
When confirmed high-priority orders or approved quotes require ring-fenced inventory, log their allocated Supply UIDs into `09_Reservations_Ledger` and set status to `Active` to shield those units from subsequent allocation runs. Verify physical warehouse constraints, carrier slots, and supplier capacity before committing delivery dates or issuing binding POs in your ERP.

> **Browser Demo vs. Full Excel Scope:** You can test a simplified version of the 5-tier sourcing sequence and split-delivery logic in the [Interactive Browser Trial Experience](https://hyvoid.github.io/inventory-allocation-fulfillment-excel/). Bulk ERP snapshot imports, persistent `09_Reservations_Ledger` tracking, full PO-to-shipment deduplication, MOQ/pack-rounded procurement planning, and `13_Audit_Validation` controls require the [Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/gxemem?utm_source=github&utm_medium=GitHub%20README).

---

## The Business Logic & Methodology

### The Industry Logic Behind Multi-Location ATP & Fulfillment (and 4 Costly Blind Spots)

> **Core Principle:** Knowing how many units sit physically in a warehouse network is not the same as knowing whether a customer order can be delivered on time. Reliable fulfillment commitments require evaluating **net protected availability**, **deduplicated inbound supply**, **inter-node transfer timing**, and **post-allocation net deficits** inside one unified supply ledger.

Multi-node distributors operating hub-and-spoke networks (such as a Central DC plus 10–30+ regional branches) repeatedly hit four structural blind spots when reconciling ERP exports manually:

#### 1. The "100 Units On-Hand" ATP Illusion
- **What happens in practice:** A warehouse WMS snapshot displays $100$ physical units on hand, so sales confirms an urgent order immediately.
- **Why the common approach fails:** Physical balances include stock already spoken for. If $30$ units are committed to open pick tickets, $20$ units are locked as protected safety stock, and $10$ units are held under an active quote reservation, only $40$ units remain genuinely available.
- **The consequence:** Teams double-book stock across branches and channels, triggering warehouse short-picks and missed OTIF promises.
- **How this workbook addresses it:** `05_Inv_On_Hand` and `08_Supply_Ledger` compute net transferable availability as:
  $$\text{Net Transferable Qty} = \max(0,\ \text{Physical QOH} - \text{Committed Qty} - \text{Protected Qty})$$
  and further deduct active `09_Reservations_Ledger` holds before any unit enters `10_Allocation_Engine`.

#### 2. The "160 Units Inbound" PO vs. In-Transit Double-Counting Trap
- **What happens in practice:** An open purchase order report shows $100$ units on order with an overseas supplier, while the freight forwarder's container manifest shows $60$ of those exact units currently on the water.
- **Why the common approach fails:** Summing open PO tables and in-transit spreadsheets independently makes the network appear to have $160$ units of inbound supply when only $100$ net units exist ($60$ in transit + $40$ still pending at the factory).
- **The consequence:** Planners delay replenishment orders based on phantom pipeline supply, causing stockouts weeks later.
- **How this workbook addresses it:** `06_PO_Pipeline` and `07_In_Transit_OTW` link via composite keys (`PO_Number|PO_Line_ID`) to calculate:
  $$\text{Net Pending PO Qty} = \max(0,\ \text{PO Open Qty} - \text{Matched OTW Qty})$$
  and assign every discrete supply batch a unique Supply UID inside `08_Supply_Ledger`.

#### 3. The "Stock Exists Somewhere" Timing & Transfer Blind Spot
- **What happens in practice:** An analyst sees $50$ free units sitting in a distant store or an incoming container and promises delivery for next week.
- **Why the common approach fails:** Stock availability without timing logic ignores inter-branch transfer transit days, customs clearance buffers, and split-shipment bottlenecks—where an order cannot ship complete until its slowest split source arrives.
- **The consequence:** Orders that look "in stock" on paper still fail customer requested delivery dates.
- **How this workbook addresses it:** `10_Allocation_Engine` combines supply readiness dates with `02_Locations_Distance` transfer times and configured buffers, evaluating the **latest arrival date among split sources** against each order line's requested date in `11_WhatIf_Fulfillment`.

#### 4. The "Gross-Demand Panic Buying" Blind Spot
- **What happens in practice:** One regional branch runs out of a SKU and immediately raises a vendor purchase order for full gross order demand, while a neighboring branch within transfer radius holds excess slow-moving stock.
- **Why the common approach fails:** Purchasing directly off branch-level gross demand bypasses network rebalancing, ignores matched inbound containers, and overlooks supplier MOQ and pack-size rounding rules.
- **The consequence:** Working capital piles up in redundant inventory while urgent true deficits lack clear PO release dates.
- **How this workbook addresses it:** `10_Allocation_Engine` cascades remaining demand through all five network tiers (`Remaining_n = max(0, Remaining_{n-1} - Allocated_n)`), feeding only true post-allocation net shortages into `12_Procurement_Summary`.

---

### Why Understanding Multi-Tier ATP Is Easy — But Applying It Yourself Breaks Down

Individually, subtracting committed stock or deducting shipped quantities from a PO sounds simple. Building and maintaining a multi-location allocation model manually in Excel breaks down because six operational dependencies interact simultaneously:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Cascading 5-Tier Demand Remainder** | Independent `VLOOKUP`/`SUMIFS` columns per warehouse check the same gross order quantity repeatedly, over-allocating the same line across multiple tiers. | Carries updated remaining demand sequentially across all five tiers (`Local` $\rightarrow$ `Nearby` $\rightarrow$ `Central DC` $\rightarrow$ `In-Transit` $\rightarrow$ `Open PO`) inside `10_Allocation_Engine`. |
| **Unified Multi-Source Supply Ledger** | Keeping on-hand stock, containers, and POs on separate sheets prevents consistent UID tracking, reservation deductions, and readiness-date comparisons. | Consolidates all three supply types into one unified `08_Supply_Ledger` via `VSTACK`, `HSTACK`, and `EXPAND` with unique Supply UIDs. |
| **PO-to-Container Key Integrity** | Partial container shipments split across blanket POs lose linkage when container rows lack valid PO-line references, silently reviving double-counting. | Enforces composite `PO_Number\|PO_Line_ID` keys between `06_PO_Pipeline` and `07_In_Transit_OTW`, flagging orphaned shipments in `13_Audit_Validation`. |
| **Active vs. Expired Quote Holds** | Manual "reserved" notes stay typed in spreadsheet comments long after quotes expire, permanently trapping sellable ATP stock. | Tracks reservations structurally in `09_Reservations_Ledger` with `Active` status, creation dates, and `TODAY()` expiration checks driven by `00_Config_Params`. |
| **Split-Source Limiting Delivery Date** | An order split across local stock (ready today) and an in-transit container (arriving in 18 days) gets misclassified as "On-Time" if formulas check only the primary source date. | Evaluates arrival dates across all allocated split tiers and compares the limiting (latest) arrival date against requested delivery date to compute true delay days. |
| **MOQ, Pack-Size & Lead-Time Coupling** | Buyers manually round deficits and back-calculate PO release dates on scratch tabs, leaving out customs/transfer buffers or over-ordering when MOQ multipliers change. | Centralizes pack-size rounding (`B11`), MOQ multiplier (`B12`), and vendor lead times (`03_Vendors_Leadtime`) to automate `12_Procurement_Summary`. |

---

### Disconnected ERP Spreadsheets vs. This Workbook

Experienced supply chain analysts can reconcile exports manually given enough time each week. The practical difference is repeatability, cross-tier consistency, and pre-flight error control:

| Real-World Challenge | Common DIY / Manual ERP Export Approach | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Multi-Warehouse Sourcing & Split Orders** | Checking branch sheets one by one and emailing store managers to ask whether stock is actually free. | Automates a configurable 5-tier sourcing sequence with transfer-radius eligibility and split-fulfillment tracking. |
| **Inbound Pipeline Visibility** | Summing separate PO and forwarder spreadsheets, risking double-counted ocean freight during peak seasons. | Deduplicates in-transit manifests directly against open PO lines inside a single unified supply ledger. |
| **Quote & VIP Stock Ring-Fencing** | Tracking holds in sticky notes, emails, or ad-hoc spreadsheet tabs that quickly go stale or over-allocate stock. | Maintains a persistent `09_Reservations_Ledger` reconciled against gross supply and checked for over-reservations and expirations. |
| **Pre-Execution Data Governance** | Discovering missing SKU codes, bad location IDs, or negative balances only after warehouse picking fails. | Consolidates blocking exceptions and warnings in `13_Audit_Validation` before planners release transfers or POs—while leaving final carrier, supplier, and ERP execution decisions under your team's control. |

---

## Who Uses It & Supported Scenarios

### Intended Users
- **Inventory Planners & Demand/Supply Analysts:** Replace ad-hoc `VLOOKUP` spreadsheets with a structured multi-echelon ATP, allocation, and DRP planning model ahead of weekly S&OP reviews.
- **Order Management (OM) & Fulfillment Coordinators:** Evaluate line-level OTIF feasibility, compare split-shipment options across regional locations, and manage persistent quote/VIP stock holds in `09_Reservations_Ledger`.
- **Procurement Specialists & Purchasing Managers:** Eliminate phantom PO/container double-counting and generate MOQ- and pack-size-adjusted net replenishment recommendations with suggested release dates.
- **Multi-Location Operations & DC Managers:** Rebalance stock across hub-and-spoke networks (e.g., 5 to 30+ nodes) using configurable transfer-radius rules before triggering external vendor POs.
- **ERP Implementation Consultants & Supply Chain Engineers:** Use the transparent 14-worksheet architecture to prototype and validate Distributed Order Management (DOM) rules prior to configuring NetSuite, SAP, or Dynamics.

### Supported Scenarios
- **Hub-and-Spoke Network Rebalancing:** Routing branch shortages to eligible nearby locations within transfer radius before drawing down the Central DC or raising supplier POs.
- **Overseas Container & Blanket PO Reconciliation:** Tracking partial sea-freight containers against long-lead-time factory POs without inflating projected inbound supply.
- **B2B Project Quote Ring-Fencing:** Holding allocatable supply for active high-priority quotes while flagging expired reservations so trapped stock returns to ATP.
- **What-If Order Promising & Net MRP Screening:** Testing delivery feasibility for incoming bulk orders and isolating exact net purchase deficits and required order release dates.

### Scope Boundaries & Limitations
This workbook (OFIA) is an **offline analytical decision-support and planning layer**—not a transactional ERP, Warehouse Management System (WMS), Transportation Management System (TMS), or automated EDI purchasing engine. Out of the box, it does **not**:
- Automatically execute warehouse transfers, reserve stock inside your live ERP, create vendor purchase orders, or send customer notifications.
- Confirm real-time supplier factory capacity, carrier booking slots, or actual customs clearance times beyond what is entered in its source tables.
- Guarantee live stock accuracy if imported ERP/WMS snapshots are stale, incomplete, or use inconsistent SKU, location, or PO-line identifiers.
- **Excel compatibility & volume bounds:** Uses modern Excel dynamic-array and lambda functions (`MAP`, `BYROW`, `LET`, `HSTACK`, `VSTACK`, `EXPAND`, `SEQUENCE`, `FILTER`, `UNIQUE`, `SORT`, `XLOOKUP`). Requires **Microsoft 365** or **Excel 2024** (or Excel for the Web); Excel 2016, Excel 2019, and perpetual Excel 2021 without `MAP`/`BYROW`/`HSTACK`/`VSTACK`/`EXPAND` are not supported. Recommended planning guidance is up to **50,000 rows per detail sheet** (approximately **150,000 rows across the workbook**).

---

## Technical Details

<details>
<summary><strong>For technical reviewers, Excel practitioners, and supply chain engineers (14-Sheet Architecture, Formulas, Validation, Daily Procedure & Troubleshooting)</strong></summary>

### Workbook Architecture (14 Worksheets Across 4 Layers)

| Layer | Primary Responsibility | Worksheets |
| :--- | :--- | :--- |
| **Configuration & Master Data** | Centralize operating rules and product, location, and supplier reference data | `00_Config_Params`, `01_Item_Master`, `02_Locations_Distance`, `03_Vendors_Leadtime` |
| **Operational Input** | Capture demand, physical inventory, open POs, and goods in transit | `04_Sales_Demand`, `05_Inv_On_Hand`, `06_PO_Pipeline`, `07_In_Transit_OTW` |
| **Calculation & Allocation** | Build unified supply ledger, track persistent reservations, run 5-tier allocation | `08_Supply_Ledger`, `09_Reservations_Ledger`, `10_Allocation_Engine` |
| **Decision Outputs & Controls** | Present line-level fulfillment results, net procurement plans, and audit exceptions | `11_WhatIf_Fulfillment`, `12_Procurement_Summary`, `13_Audit_Validation` |

#### Detailed Worksheet Responsibilities

- **`00_Config_Params`:** Central parameters for fulfillment policies, inventory protection, transfer radius, timing buffers, pack-size rounding switch (`B11`), MOQ multiplier (`B12`), reservation validity days, and currency display.
- **`01_Item_Master`:** SKU-level reference attributes including descriptions, standard pack quantities, unit costs, and preferred supplier references.
- **`02_Locations_Distance`:** Origin-to-destination distance and transfer lead-time matrix determining nearby-store eligibility and transit delays.
- **`03_Vendors_Leadtime`:** Supplier master and replenishment lead-time components driving suggested PO release and expected arrival dates.
- **`04_Sales_Demand`:** Order-line demand, demand type (confirmed order vs. quote), SKU, destination, requested quantity, and requested delivery date.
- **`05_Inv_On_Hand`:** Physical stock snapshots by location and SKU, committed quantities, and protection calculation inputs.
- **`06_PO_Pipeline`:** Open purchase-order lines, open quantities, and matched in-transit deductions.
- **`07_In_Transit_OTW`:** Shipment/container manifests, linked PO-line keys, shipped quantities, and expected arrival dates.
- **`08_Supply_Ledger`:** Consolidated supply ledger combining on-hand, in-transit, and net pending PO supply with unique Supply UIDs, readiness dates, gross available quantities, active reservations, and net allocatable quantities.
- **`09_Reservations_Ledger`:** Persistent reservation register linking order lines to Supply UIDs with status (`Active`), creation date, and validity audit fields.
- **`10_Allocation_Engine`:** Executes the 5-tier sourcing cascade, tracks split allocations and remaining demand per tier, and derives total allocated quantity and limiting arrival dates.
- **`11_WhatIf_Fulfillment`:** Order-level decision view showing allocated quantity, unmet quantity, fulfillment status (`Full & On-Time`, `Late`, `Partial`, `Shortage`, `Quote Pending`), primary source, split-order flag, EDD, delay days, and recommended action.
- **`12_Procurement_Summary`:** Consolidates post-allocation net deficits by SKU and destination with supplier mapping, MOQ/pack-adjusted purchase quantities, suggested PO start dates, expected arrival dates, and timing feasibility.
- **`13_Audit_Validation`:** Central exception monitor classifying blocking critical errors and review warnings prior to operational execution.

### Browser Trial Architecture vs. Excel Workbook

The GitHub Pages trial (`https://hyvoid.github.io/inventory-allocation-fulfillment-excel/`) implements a browser-based interactive walkthrough of the multi-tier sourcing and delivery feasibility logic. It does not replicate the 14-worksheet relational Excel architecture, `09_Reservations_Ledger` persistence, bulk ERP CSV/XLSX pasting, `12_Procurement_Summary` MOQ/pack rounding, or `13_Audit_Validation` pre-flight circuit breaker.

### Formula Reference & Core Calculation Patterns

#### 1. Modern Excel Functions Used

| Function | Role in Workbook |
| :--- | :--- |
| `FILTER`, `UNIQUE`, `SORT` | Extract active demand, eligible supply batches, distinct SKU-location keys, and validation exceptions |
| `XLOOKUP`, `SUMIFS` | Retrieve master attributes and aggregate quantities by PO-line key, Supply UID, SKU, location, or reservation status |
| `MAP`, `BYROW`, `LET` | Apply row-level dynamic array logic cleanly without manual formula dragging |
| `HSTACK`, `VSTACK`, `EXPAND`, `SEQUENCE` | Construct the unified multi-source `08_Supply_Ledger` and combined analytical arrays |
| `TODAY`, `MAX` | Compute reservation age, supply readiness dates, and non-negative availability/remainder floors |

#### 2. Conceptual Formula Patterns

- **Net Transferable Inventory:**
  ```excel
  =MAX(0, Physical_QOH - Committed_Qty - Protected_Qty)
  ```
- **PO-to-In-Transit Reconciliation (`PO_Unique_Key = PO_Number & "|" & PO_Line_ID`):**
  ```excel
  =SUMIFS('07_In_Transit_OTW'!E:E, '07_In_Transit_OTW'!D:D, PO_Unique_Key)
  =MAX(0, PO_Open_Qty - OTW_Matched_Qty)
  ```
- **Active Reservation Deduction & Net Supply (`08_Supply_Ledger`):**
  ```excel
  =SUMIFS('09_Reservations_Ledger'!H:H, '09_Reservations_Ledger'!F:F, Supply_UID, '09_Reservations_Ledger'!I:I, "Active")
  =MAX(0, Gross_Available_Qty - Active_Reserved_Qty)
  ```
  *(Over-reservations where `Active_Reserved_Qty > Gross_Available_Qty` are surfaced separately in `13_Audit_Validation`.)*
- **5-Tier Allocation Cascade & Delivery Delay:**
  $$\text{Remaining}_{n} = \max(0,\ \text{Remaining}_{n-1} - \text{Allocated}_{n}), \quad \text{Allocated Total} = \sum_{n=1}^{5} \text{Allocated}_{n}$$
  $$\text{Unmet Qty} = \max(0,\ \text{Requested Qty} - \text{Allocated Total}), \quad \text{Delay Days} = \max(0,\ \text{EDD} - \text{Requested Delivery Date})$$
  *(For split-fulfilled lines, EDD equals the latest modeled arrival date across all allocated sources.)*
- **Procurement Sizing (`12_Procurement_Summary`):** Applies `00_Config_Params!B12` (MOQ multiplier) and, when `00_Config_Params!B11` is enabled, rounds net deficit upward to the next standard pack-size multiple.

### Validation Rules (`13_Audit_Validation`)

| Validation Area | What Is Checked | Operational Risk Prevented |
| :--- | :--- | :--- |
| **Item & Location Masters** | Unique SKU keys, valid pack quantities, valid origin/destination location codes | Broken lookups and invalid transfer-radius eligibility |
| **Demand Integrity** | Valid order/line IDs, SKU references, requested quantities, and Excel dates | Misleading OTIF statuses and unmet-quantity errors |
| **PO & In-Transit Integrity** | Consistent `PO_Number\|PO_Line_ID` keys, valid quantities and arrival dates | Orphaned shipments and double-counted inbound supply |
| **Supply & Reservation Compliance** | Gross vs. active reserved vs. net availability; reservation status, UID match, and expiration age | Over-reservation conflicts and stale expired quote holds |
| **Allocation & Timing Integrity** | Tier allocations within eligible supply; sequential remaining-demand cascade; comparable dates | Duplicate stock allocation and misclassified On-Time/Late statuses |
| **Procurement Logic** | Consistent net deficits, preferred supplier mappings, pack sizes, and lead times | Under-sized or mistimed replenishment orders |

*Severity Guidance:* Investigate and fix **Critical exceptions** before relying on affected outputs; review **Warnings** to verify business impact. A clean audit result confirms internal workbook rule compliance—it does not verify external ERP completeness or real-world carrier capacity.

### Daily Operating Procedure

1. **Refresh source inputs** in `04_Sales_Demand`, `05_Inv_On_Hand`, `06_PO_Pipeline`, and `07_In_Transit_OTW` (plus any master-data updates).
2. **Recalculate the workbook** (ensure **Automatic** calculation is active; use `Ctrl + Alt + F9` for a full forced recalculation if needed).
3. **Audit exceptions first** in `13_Audit_Validation` and resolve critical errors.
4. **Update persistent holds** in `09_Reservations_Ledger` for confirmed commitments using exact Supply UIDs and `Active` status.
5. **Review order fulfillment** in `11_WhatIf_Fulfillment` to address late, partial, or shortage lines.
6. **Review net purchasing** in `12_Procurement_Summary` for order quantities, preferred vendors, and suggested PO release dates.
7. **Confirm external execution** (warehouse stock, transfers, carrier schedules, supplier capacity) before issuing ERP transactions or customer promises.

### Compatibility, Scale & Troubleshooting

- **Excel Version:** Requires **Microsoft 365**, **Excel 2024**, or **Excel for the Web** supporting `MAP`, `BYROW`, `HSTACK`, `VSTACK`, `EXPAND`, `LET`, `FILTER`, `UNIQUE`, `SORT`, and `XLOOKUP`. Excel 2016, Excel 2019, and perpetual Excel 2021 without these dynamic-array/lambda functions are not supported.
- **Recommended Volume:** Up to **50,000 rows per detail sheet** and approximately **150,000 rows across the workbook** (archive closed historical orders if recalculation slows).
- **Editing Integrity:** Do not overwrite formula-generated columns, rename worksheets/headers referenced by formulas, or edit individual calculation formulas instead of updating `00_Config_Params`.
- **`#SPILL!` errors:** Clear unintended values, spaces, or merged cells obstructing a dynamic array's spill range without deleting the anchor formula.
- **New data does not update results:** Confirm Excel is set to **Automatic** calculation (`Formulas -> Calculation Options`), verify data sits inside supported input ranges, and run `Ctrl + Alt + F9`.
- **Parameter edits have no effect:** Verify the value sits in the exact `00_Config_Params` cell (do not insert/shift parameter cells) and force recalculation.
- **Dates appear as 5-digit numbers (e.g., `45628`):** Apply a date format (`YYYY-MM-DD`) via Format Cells (`Ctrl + 1` / `Cmd + 1`).

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest improvements, report issues, or follow product updates through the links below:

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the Report a bug issue form](https://github.com/HyVoid/inventory-allocation-fulfillment-excel/issues/new?template=bug-report.yml) under this repository's **Issues** tab *(include your workbook version, Excel version, affected worksheet or workflow step, expected vs. actual result, and reproducible steps)*
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy & data handling reminder: Share synthetic or adequately de-identified examples only. Do not publish raw workbooks, customer orders, real SKU or supplier master lists, warehouse addresses, shipment manifests, customs documents, commercially sensitive purchasing records, or credentials in public GitHub issues or discussions. Use invented SKUs, location codes, and order IDs. For browser-based tools, do not infer data storage, transmission, or retention behavior from the user interface alone—use synthetic data whenever uncertain.*

---

## About Theseus Workshop

**Practical Tools for Clearer Business Decisions.**

Theseus Workshop turns recurring operational and industry logic into editable, unlocked Excel workbooks and operational guides. We build focused spreadsheet systems for teams and independent operators who need traceable calculations in familiar tools.

- **Get this workbook:** [View Multi-Location Inventory Allocation & ATP Planner in the Workshop](https://theseusworkshop.com/l/gxemem?utm_source=github&utm_medium=GitHub%20README)
- **Explore all nine domains on GitHub:** [Business Decision Toolbox](https://github.com/HyVoid/business-decision-toolbox)
- **Publisher standards and background:** [About Theseus Workshop](https://github.com/HyVoid/HyVoid)

### Companion Tools

If your multi-location fulfillment workflow connects to inventory reconciliation, reorder-point forecasting, or container loading, these adjacent tools cover related supply chain decisions:

- **[multi-node-inventory-reconciliation-abandonded](https://github.com/HyVoid/multi-node-inventory-reconciliation-abandonded)** — Reconciles inventory records across multiple operating nodes to identify why locations disagree on stock positions.
- **[inventory-planning-reorder-point-excel](https://github.com/HyVoid/inventory-planning-reorder-point-excel)** — Forecasts replenishment needs by combining demand trends, lead-time risk, purchasing recommendations, and working-capital exposure.
- **[Multi-Store-Inventory-Ledger](https://github.com/HyVoid/Multi-Store-Inventory-Ledger)** — Tracks inventory movement, processing loss, and stock exposure across factories, warehouses, and retail stores.
- **[Cross-Border-DTC-Inventory-Governance-Console](https://github.com/HyVoid/Cross-Border-DTC-Inventory-Governance-Console)** — Reconstructs true purchasing demand by isolating pre-order obligations and expected returns from raw sales data.
- **[Universal-3D-Cargo-Loading-Optimization-Simulator](https://github.com/HyVoid/Universal-3D-Cargo-Loading-Optimization-Simulator)** — Simulates 3D cargo loading configurations to improve container space utilization and shipping efficiency.

---

## License

The files in this repository are licensed under the **Apache License 2.0**.

See the repository's [LICENSE](LICENSE) file for the complete license terms. If packaged Excel deliverables downloaded via external store listings specify additional or separate terms, refer to the license documentation included with that package.

---

## Keep Thinking with Theseus Workshop

Every repository in Theseus Workshop documents the logic behind a recurring operational decision. Pick up where it helps most:

1. **Put this method to work:** [View Multi-Location Inventory Allocation & ATP Planner in the Workshop](https://theseusworkshop.com/l/gxemem?utm_source=github&utm_medium=GitHub%20README) to inspect workbook previews and download the editable Excel workbook.
2. **Read the logic behind the numbers:** [Explore the Journal](https://blog.theseusworkshop.com/) for operational guides on calculation rules, assumptions, and decision trade-offs.
3. **Look through other operational domains:** [Browse the Workshop](https://theseusworkshop.com/) to inspect editable workbooks and free starter sheets across nine domains. Buying is optional.
4. **Follow for the long term:** [Subscribe by email](https://theseusworkshop.com/subscribe) or follow the [RSS feed](https://blog.theseusworkshop.com/feed.xml) for quiet notes on new operational guides, free starter sheets, and domain workbooks.

---

**Theseus Workshop**  
*Stay Curious. Choose Thoughtfully. Deliver Reliably.*

Build the judgment everyday work rarely teaches.  
**Keep thinking with Theseus Workshop.**
