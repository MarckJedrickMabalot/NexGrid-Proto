# NexGrid Interactive Demo

A browser-based simulation of how the NexGrid blockchain-powered Renewable Energy Credit (REC) platform works — built for team visualization and hackathon presentation.

**No installation required. Open `index.html` directly in any browser.**

---

## What This Demo Shows

The screen is split into two halves:

**Left side — Neighborhood Scene**
- House A (green) has solar panels and acts as the **Prosumer/Seller**
- House B (blue) has no panels and acts as the **Consumer/Buyer**
- Animated energy particles show the flow of electricity and $GRID tokens between houses, the grid, and the blockchain
- Info bubbles show live values: solar generation, kWh exported, token price, credits owned, and savings

**Right side — Mobile App Mockup**
- Switch between **Seller View** (House A) and **Buyer View** (House B)
- Shows the NexGrid app as a Filipino household would see it
- All values update in real time as the simulation runs

---

## How to Run the Simulation

Click **▶ Run Next Step** on the Seller screen to walk through all 5 stages:

| Step | What Happens |
|---|---|
| **1. Idle** | Solar panels are active, sunny day |
| **2. Export** | House A generates 14 kWh, exports 8 kWh surplus to the grid. Particles flow from House A → grid wire. |
| **3. Mint** | NexGrid reads the meter data and mints 8 $GRID tokens on-chain. A cryptographic hash is generated. |
| **4. Buy** | House B purchases the 8 $GRID credits. A GCash QR code appears. Particles flow from House B → House A (payment). |
| **5. Settle** | End-of-month reconciliation. Batelec applies the credit offset. House B's ₱5,000 bill is reduced. House A receives net GCash payout. |

Use **↺ Reset Simulation** to start over.

---

## The Math Behind It

| | Rate | Source |
|---|---|---|
| Standard net metering (what Batelec pays) | ₱9.07/kWh | Meralco June 2026 |
| Full retail rate (what buyers pay Batelec) | ₱14.48/kWh | Meralco June 2026 |
| NexGrid clearing price | ₱11.78/kWh | Midpoint formula |
| Platform fee | 4.5% (split 2.25% NexGrid / 2.25% Batelec) | Configurable |

**Settlement Price = (Export Rate + Retail Rate) ÷ 2**
= (9.07 + 14.48) ÷ 2 = **₱11.78/kWh**

For an 8 kWh transaction:
- Seller earns: ₱94.24 gross → ₱89.52 net (after fees) vs ₱72.56 from standard NM
- Buyer pays: ₱94.24 via GCash instead of ₱115.84 to Batelec → saves ₱21.60
- NexGrid earns: ₱2.12 (2.25%)
- Batelec earns: ₱2.12 (2.25% integration fee)

---

## Key Features Demonstrated

- ⛓ **On-Chain Energy Credit Issuance** — $GRID tokens minted per verified kWh exported
- 📐 **Deterministic Algorithmic Pricing** — Fixed midpoint formula, no bidding or volatility
- 💳 **Non-Custodial P2P Settlement** — Buyer pays seller directly via GCash/Maya QR; NexGrid never holds funds
- 📊 **Utility Billing Reconciliation** — Credits offset the generation charge component of the monthly bill
- 🌿 **Carbon Impact Tracking** — CO₂ offset calculated at 0.65 kg/kWh (PH grid emission factor)
- 🔒 **Cryptographic Hash Verification** — Every meter reading hashed and recorded on-chain
- 🔔 **Grid Stability Protocol** — Demand response and wet/dry season load balancing

---

## Project Context

This demo was built for the NexGrid hackathon submission by:
- **Jed** — Project Manager
- **Mara** — Research & Economics
- **Khyle** — Development
- **Emman** — Development

Built with plain HTML, CSS, and vanilla JavaScript. No frameworks, no dependencies, no build step.

---

## File Structure

```
nexgrid-demo/
├── index.html    ← The entire simulation (single file)
└── README.md     ← This file
```

To share with teammates: upload both files to GitHub and share the repository link. They can download and open `index.html` in Chrome, Firefox, or Edge.

For a live hosted version, enable **GitHub Pages** on the repository (Settings → Pages → Deploy from main branch).
