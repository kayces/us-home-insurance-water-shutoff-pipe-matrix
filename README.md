# US Homeowners Insurance Automatic Water-Shutoff & ASTM Pipe-Sizing Matrix

Open compliance and plumbing-engineering dataset mapping **8 major US homeowners insurance carriers** (State Farm California & national renewals, Chubb Masterpiece, PURE, Farmers, USAA, Amica, Nationwide, Travelers & Mercury), **8 ASTM CTS vs. IPS main water pipe outer-circumference standards**, and **14 audited smart water shutoff valves, transition fittings, and red-flag underwriting traps**.

> **Need to match your exact pipe tape-measure circumference, pre-stage SharkBite / NPSM / Dielectric BOM fittings, or print a 1-page Licensed Plumber & Underwriter Spec Sheet?**
> Run the free browser workbench at **[WaterShutoffCalc (`water-shutoff.web-tools-box.com`)](https://water-shutoff.web-tools-box.com/)**:
> - [Home Insurance Underwriter Mandate & Discount Checker](https://water-shutoff.web-tools-box.com/#tab-ins)
> - [Tape-Measure & US $1 Bill (`6.14"`) Pipe Circumference to Valve SKU + BOM Matcher](https://water-shutoff.web-tools-box.com/#tab-pipe)
> - [5-Year Cut-In Inline vs. No-Cut Clamp-On ROI Calculator](https://water-shutoff.web-tools-box.com/#tab-roi)

## Dataset Files

| File | Description |
|---|---|
| [`us-insurance-water-shutoff-matrix.json`](./us-insurance-water-shutoff-matrix.json) | Complete structured JSON combining all 8 US insurance carrier underwriting rules, 8 ASTM CTS/IPS pipe circumference formulas, and 14 hardware SKUs & traps |
| [`carriers-shutoff-rules.csv`](./carriers-shutoff-rules.csv) | Spreadsheet-ready table comparing inline flow-shutoff mandates, clamp-on eligibility, Flume 2 rejection rules, and required proof of installation across 8 insurers |
| [`pipe-circumference-astm-cts-ips.csv`](./pipe-circumference-astm-cts-ips.csv) | North American ASTM B88/F876/D2846 (CTS) vs. ASTM D1785/A53 (IPS) outer circumference (`in` / `mm` / `% of US $1 bill`) to exact Moen Flo / Phyn Plus / YoLink Bulldog SKU lookup |
| [`shutoff-valves-sku-bom.csv`](./shutoff-valves-sku-bom.csv) | 14 audited valves (`900-001`, `900-006`, `900-002`, `PHYPF007`, StreamLabs, YoLink X3 Bulldog, EcoNet EVC200, WaterCop, FloLogic 3.5), transition fittings (`UR088A`/`UR094A`, `LF3001A-DU`), and buyer traps |

## Three Expensive Homeowner & Plumbing Mistakes Exposed

1. **The `Flume 2` "Monitor-Only" Non-Renewal Rejection Trap**: When homeowners receive a 60-day policy cure notice from **State Farm California, Chubb, PURE, or Travelers/Mercury** requiring an *Automatic Whole-Home Water Shutoff System*, thousands mistakenly order the $249 Flume 2 because it straps to the utility meter with zero plumbing. **Flume 2 has NO physical shutoff valve**—if a supply hose bursts while you are traveling, it sends smartphone alerts while the home floods, and underwriters reject it for shutoff mandates. Read: [Flume 2 Insurance Shutoff Trap Audit](https://water-shutoff.web-tools-box.com/flume-2-insurance-shutoff-trap/) & [Moen Flo vs. Flume 2](https://water-shutoff.web-tools-box.com/moen-flo-vs-flume-2/).
2. **The `3.30"` White Schedule 40 PVC (`3/4" IPS`) vs. `1" Copper (CTS)` Sizing Trap**: Copper, PEX, and cream potable CPVC follow **Copper Tube Size (CTS)** (`3/4"` = `0.875"` OD = **`2.75"`** circumference; `1"` = `1.125"` OD = **`3.53"`** circumference). White Schedule 40 PVC and gray galvanized steel follow thicker **Iron Pipe Size (IPS)** (`3/4"` = `1.050"` OD = **`3.30"`** circumference; `1"` = `1.315"` OD = **`4.13"`** circumference). Homeowners who measure `3.30"` on white PVC without checking CTS vs. IPS routinely order the $749 1-inch valve (`900-006`) and CTS SharkBite fittings that refuse to fit! Read: [How to Measure Main Water Pipe Circumference ($1 Bill & Tape Method)](https://water-shutoff.web-tools-box.com/how-to-measure-main-water-pipe-circumference/).
3. **Round-Wheel Multi-Turn Gate Valves, Galvanized Electrolysis & Bare Phyn Threads**:
   - **Round-wheel gate valves** take 4–6 full 360-degree turns (`1,440°–2,160°`) to close—**zero 90-degree clamp-on robots (YoLink / EcoNet Bulldog) can turn a gate valve** ([Ball Valve vs. Gate Valve Check](https://water-shutoff.web-tools-box.com/ball-valve-vs-gate-valve-shutoff-identification/)).
   - **Phyn Plus 2nd Gen (`PHYPF007`)** ships with bare `1" Male NPSM` threads and zero adapters in the box—pre-stage two `1" NPSM x 3/4" (or 1") brass swivel union adapters` ([Moen Flo vs. Phyn Plus 2nd Gen](https://water-shutoff.web-tools-box.com/moen-flo-vs-phyn-plus-2nd-gen/)).
   - **Pre-1970 gray galvanized steel mains** require two **Lead-Free Dielectric Unions (`LF3001A-DU`)** when joining a brass smart valve to prevent galvanic thread corrosion ([Self-Purchase Hardware + Plumber BOM Savings Guide](https://water-shutoff.web-tools-box.com/diy-hardware-plumber-install-bom-guide/)).

## 1. US Homeowners Insurance Carrier Shutoff Rules (8 Carriers)

Underwriting proof checklist: [Insurance Water Shutoff Proof of Installation Guide](https://water-shutoff.web-tools-box.com/insurance-water-shutoff-proof-of-installation-guide/)

| Carrier | Underwriting Tier | Typical Credit / Mandate | Inline Cut-In Valve | Clamp-On Ball Robot | Flume 2 Meter Strap |
|---|---|---|---|---|---|
| [State Farm](https://water-shutoff.web-tools-box.com/state-farm-california-water-shutoff-valve-requirements/) | `CA NON-RENEWAL MANDATE · BROAD BRAND LIST` | 5% – 10% (varies by state; mandatory for select CA/high-value renewals) | APPROVED | CONDITIONAL | REJECTED FOR SHUTOFF MANDATES |
| [Chubb (Masterpiece)](https://water-shutoff.web-tools-box.com/chubb-automatic-water-shutoff-approved-list/) | `STRICT INLINE MANDATE · PARTNER ROSTER` | 5% – 15% (plus mandatory for many high-value & vacant Masterpiece homes) | MANDATED | REJECTED | REJECTED |
| [PURE Insurance](https://water-shutoff.web-tools-box.com/pure-insurance-water-shutoff-valve-requirements/) | `HIGH-VALUE INLINE MANDATE` | 5% – 12% (frequently required for $1M+ homes, older plumbing & vacant/secondary residences) | MANDATED | GENERALLY REJECTED | REJECTED |
| [Farmers Insurance](https://water-shutoff.web-tools-box.com/farmers-insurance-moen-flo-discount-requirements/) | `OFFICIAL MOEN FLO PARTNER · CA RISK TIER` | 5% – 10% (state-dependent; required on select CA & 30+ yr home renewals) | APPROVED — Moen Flo is Farmers' flagship strategic partner | CONDITIONAL | MONITOR ONLY |
| [USAA](https://water-shutoff.web-tools-box.com/usaa-connected-home-water-shutoff-discount/) | `CONNECTED HOME DISCOUNT · UP TO ~8%` | 3% – 8% (varies by state & linked Connected Home devices) | APPROVED | QUALIFIES | CHECK CONNECTED HOME LIST |
| [Amica Mutual](https://water-shutoff.web-tools-box.com/amica-smart-water-monitor-shutoff-discount/) | `FLUME PARTNER + SHUTOFF CREDITS` | 3% – 10% (varies by state; select states offer subsidized/no-cost Flume monitors) | APPROVED | QUALIFIES | MONITOR PARTNER ONLY |
| [Nationwide](https://water-shutoff.web-tools-box.com/nationwide-smart-home-water-shutoff-requirements/) | `SMART HOME CREDIT + DEDUCTIBLE PERKS` | 4% – 10% (plus select program deductible forgiveness up to $1,000) | APPROVED | QUALIFIES | MONITOR TIER ONLY |
| [Travelers & Mercury Insurance](https://water-shutoff.web-tools-box.com/travelers-mercury-water-shutoff-valve-requirements/) | `CA/REGIONAL MANDATES + SMART CREDITS` | 5% – 10% (Mercury active across AZ, CA, GA, IL, NV, NJ, NY, OK, TX, VA) | APPROVED | CONDITIONAL | REJECTED FOR SHUTOFF MANDATES |

## 2. ASTM CTS vs. IPS Pipe Outer Circumference & US $1 Bill (`6.14"`) Lookup

| Tape Circumference | % of US $1 Bill (`6.14"`) | Actual OD | Nominal Size & Standard | Pipe Materials | Exact Inline Valve SKU |
|---|---|---|---|---|---|
| **1.96"** (50 mm) | 32% | 0.625" | **1/2" CTS** | Copper (Type K/L/M), PEX, or Cream CPVC | `900-001` (Moen Flo 3/4" (900-001) + 3/4" to 1/2" reducer bushings) |
| **2.75"** (70 mm) | 45% | 0.875" | **3/4" CTS** | Copper (Type K/L/M), PEX, or Cream CPVC | `900-001` (Moen Flo 3/4" (Model 900-001)) |
| **3.30"** (84 mm) | 54% | 1.050" | **3/4" IPS** | White Sch 40 PVC or Gray Galvanized Steel | `900-001` (Moen Flo 3/4" (Model 900-001)) |
| **3.53"** (90 mm) | 57% | 1.125" | **1" CTS** | Copper (Type K/L/M), PEX, or Cream CPVC | `900-006` (Moen Flo 1" (Model 900-006)) |
| **4.13"** (105 mm) | 67% | 1.315" | **1" IPS** | White Sch 40 PVC or Gray Galvanized Steel | `900-006` (Moen Flo 1" (Model 900-006)) |
| **4.32"** (110 mm) | 70% | 1.375" | **1-1/4" CTS** | Copper (Type K/L/M) or PEX | `900-002` (Moen Flo 1-1/4" (Model 900-002)) |
| **5.22"** (132 mm) | 85% | 1.660" | **1-1/4" IPS** | White Sch 40 PVC or Gray Galvanized Steel | `900-002` (Moen Flo 1-1/4" (Model 900-002)) |
| **5.97"** (152 mm) | 97% | 1.900" | **1-1/2" – 2" CTS/IPS Estate** | Large Copper/PVC/Commercial Brass Main | `FLOLOGIC-150` (FloLogic System 3.5 (1.5" or 2" Full-Port Bronze)) |

## 3. Audited Automatic Shutoff Valves, BOM Fittings & Buyer Traps (14 Items)

Head-to-head engineering comparisons: [Moen Flo vs. Phyn Plus 2nd Gen](https://water-shutoff.web-tools-box.com/moen-flo-vs-phyn-plus-2nd-gen/) · [Moen Flo vs. YoLink X3 Bulldog](https://water-shutoff.web-tools-box.com/moen-flo-vs-yolink-bulldog/) · [Phyn Plus vs. YoLink X3 Bulldog](https://water-shutoff.web-tools-box.com/phyn-plus-vs-yolink-bulldog/) · [YoLink X3 Bulldog vs. EcoNet Bulldog EVC200](https://water-shutoff.web-tools-box.com/yolink-bulldog-vs-econet-bulldog/) · [Cut-In Inline vs. Clamp-On Guide](https://water-shutoff.web-tools-box.com/cut-in-inline-vs-clamp-on-shutoff-valve/)

| Hardware / Trap | Model / SKU | Underwriting Verdict | Street Price | Pipe / Valve Compatibility | Subscription |
|---|---|---|---|---|---|
| [Moen Flo 3/4" (900-001)](https://water-shutoff.web-tools-box.com/moen-flo-900-001-3-4-inch/) | `900-001` | `GREEN` INSURER GOLD STANDARD · 3/4" MAIN | $499 – $599 | 3/4" CTS (2.75" circ.) or 3/4" IPS (3.30" circ.) — includes two 3/4" NPT brass tailpieces | $0/mo core monitoring & auto-shutoff; optional $5/mo FloProtect (5-yr warranty + $5,000 deductible guarantee) |
| [Moen Flo 1" (900-006)](https://water-shutoff.web-tools-box.com/moen-flo-900-006-1-inch/) | `900-006` | `GREEN` INSURER GOLD STANDARD · 1" MAIN | $699 – $799 | 1" CTS (3.53" circ.) or 1" IPS (4.13" circ.) — includes two 1" NPT brass tailpieces | $0/mo core shutoff; optional $5/mo FloProtect (5-yr warranty + $5,000 deductible guarantee) |
| [Moen Flo 1-1/4" (900-002)](https://water-shutoff.web-tools-box.com/moen-flo-900-002-1-25-inch/) | `900-002` | `GREEN` HIGH-FLOW ESTATE · 1-1/4" MAIN | $999 – $1,099 | 1-1/4" CTS (4.32" circ.) or 1-1/4" IPS (5.22" circ.); compatible with pipes up to 1-1/2" per Moen spec | $0/mo core shutoff; optional $5/mo FloProtect ($5,000 deductible guarantee) |
| [Phyn Plus 2nd Gen (PHYPF007)](https://water-shutoff.web-tools-box.com/phyn-plus-2nd-gen-phypf007/) | `PHYPF007` | `GREEN` CHUBB PARTNER · $0 SUBSCRIPTION | $499 – $699 | 1" Male NPSM ends — REQUIRES separate 1" NPSM to 3/4" or 1" NPT adapter unions! | $0/month forever — full fixture-by-fixture usage breakdown & auto-shutoff included free |
| [StreamLabs Control (Chubb)](https://water-shutoff.web-tools-box.com/streamlabs-control-ultrasonic-shutoff/) | `SL-CONTROL` | `GREEN` CHUBB SUBSIDIARY · INSTANT CERT | $849 – $999 | Order exact 3/4" FNPT or 1" FNPT lead-free brass model (fits CTS/IPS via NPT nipples) | $0/mo Standard Plan (auto-shutoff & alerts); optional $5.99/mo ($59/yr) StreamPlus for 2-yr history & SMS |
| [YoLink X3 Bulldog Kit (No-Cut)](https://water-shutoff.web-tools-box.com/yolink-x3-bulldog-valve-robot-kit/) | `YS-5001-BDOG` | `GREEN` BEST NO-CUT DIY · $0 PLUMBER LABOR | $249 – $329 | 1/2", 3/4", 1", 1-1/4", and 1-1/2" QUARTER-TURN LEVER BALL VALVES ONLY (not wheel gate valves!) | $0/month — requires YoLink Hub/SpeakerHub for smartphone app alerts (D2D shutoff works even offline) |
| [EcoNet Bulldog EVC200](https://water-shutoff.web-tools-box.com/econet-bulldog-evc200-valve-robot/) | `EVC200` | `GREEN` BEST LOCAL Z-WAVE/HOME ASSISTANT | $215 – $265 | 1/2", 3/4", 1" standard (up to 1-1/2" with HC2XL bracket) — QUARTER-TURN LEVER BALL VALVES ONLY | $0/month — 100% local Z-Wave control with zero cloud dependency |
| [WaterCop Classic Brass Valve](https://water-shutoff.web-tools-box.com/watercop-classic-motorized-ball-valve/) | `WPKV-CLASSIC` | `GREEN` STATE FARM NAMED · ZERO CLOUD | $450 – $680 (full kit) | Order exact 3/4" FNPT or 1" FNPT forged brass valve body (1-1/4" also available) | $0/month forever — zero Wi-Fi or app account required |
| [FloLogic 3.5 (1.5"/2" Estate)](https://water-shutoff.web-tools-box.com/flologic-system-3-5-estate-shutoff/) | `FLOLOGIC-3.5` | `GREEN` CHUBB & PURE ESTATE MANDATE | $2,765 (1.5") – $3,340 (2") | 1.5" (5.97" IPS circ.) or 2" (7.46" IPS circ.) estate main water lines (also offered in 1") | $0/month required for core shutoff |
| [SharkBite Max Brass NPT Pair](https://water-shutoff.web-tools-box.com/sharkbite-max-brass-npt-adapter-kit/) | `UR088A/UR094A` | `GREEN` ESSENTIAL BOM FITTING · 400 PSI | $16 – $32 (pair of 2) | Fits 3/4" CTS (UR088A FNPT/UR134A MNPT) or 1" CTS (UR094A FNPT/UR140A MNPT) — Copper, PEX, CPVC | Buy 2 adapters (inlet + outlet) + PTFE thread tape |
| [Dielectric Union Kit (Galvanized)](https://water-shutoff.web-tools-box.com/dielectric-union-galvanized-transition-kit/) | `LF3001A-DU` | `GREEN` CODE MANDATORY · GALVANIZED MAINS | $24 – $40 (pair of 2) | 3/4" IPS (3.30" circ.) or 1" IPS (4.13" circ.) pre-1970 gray galvanized steel main supply lines | Buy 2 unions (upstream + downstream) + pipe dope & PTFE tape |
| [Flume 2 (NO Shutoff Valve!)](https://water-shutoff.web-tools-box.com/flume-2-insurance-shutoff-trap/) | `FLUME-2-MONITOR` | `RED` FAILS SHUTOFF MANDATES · NO VALVE | $199 – $269 | Straps onto municipal utility water meter (zero plumbing, zero valve actuator) | $0/mo basic alerts; paid Insight tiers for appliance breakdown |
| [$39 Tuya Plastic Arm (Stall Trap!)](https://water-shutoff.web-tools-box.com/cheap-tuya-zigbee-valve-arm-torque-failure-trap/) | `TUYA-VALVE-TRAP` | `RED` STALLS ON STIFF VALVES · UNINSURABLE | $32 – $65 | Flimsy worm-gear hose clamp slips on copper/PEX under load | $0 (Tuya/Smart Life cloud) |
| [Round-Wheel Gate Valve Trap](https://water-shutoff.web-tools-box.com/multi-turn-gate-valve-clamp-on-trap/) | `GATE-VALVE-INCOMPATIBLE` | `RED` PHYSICALLY INCOMPATIBLE · DO NOT BUY CLAMP-ON | $0 (Must Cut-In Valve Instead) | Round red/blue/green spoked wheel requiring 3 to 6 full 360° rotations to shut off | Fix once: have a licensed plumber cut in Moen Flo, Phyn Plus, or a new brass ball valve |

## Disclaimer & License

Independent plumbing-sizing and insurance underwriting reference dataset; not affiliated with State Farm, Chubb, PURE, Farmers, USAA, Amica, Nationwide, Travelers, Mercury, Moen, Phyn, YoLink, EcoNet, or Flume. Insurance mandates and protective-device credits vary by state and policy endorsement — confirm hardware eligibility in writing with your licensed insurance agent and follow local plumbing codes.

MIT License. Last synced: `2026-12-25`.
