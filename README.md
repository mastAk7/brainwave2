# 🚀 FinVest – Trust-Enforced Micro Investment Platform

> **“We don’t hope people behave well — we make good behaviour the easiest path.”**

FinVest is a behaviour-enforcing investment platform designed for micro-entrepreneurs and retail investors.  
It replaces blind cash loans with **controlled escrow, vendor-only payouts, tranche discipline, and AI-driven risk guardrails.**

---

## 📌 Problem Statement

### Borrower Side (Informal Sector)
- No formal credit history → banks reject applications  
- Complex paperwork and English forms  
- Cash loans get misused → debt traps  
- No structured accountability or mentorship

### Investor Side
- Zero visibility after funding  
- Fear of misuse and fraud  
- No reliable mechanism for small-ticket investments

> Trust collapses on both sides — FinVest rebuilds it using code.

---

## 💡 Solution Overview

FinVest converts **trust into software** using five core pillars:

1. **Escrow Control** – Investor money is locked, not handed out  
2. **Vendor-Only Payouts** – No free cash withdrawal  
3. **Tranche Releases** – Milestone-based disbursement  
4. **AI Risk Engine** – Behaviour-based decision making  
5. **Humane Recovery Ladder** – Support before punishment

### Core Promise
- Borrower never withdraws raw money  
- Escrow pays **verified suppliers directly**  
- Every tranche requires proof + healthy risk  
- Delays trigger assistance before penalties  
- Default caps investor downside

> **AI recommends → Rules decide → Escrow acts**

---

## 🏗 System Architecture

```
[Borrower App]        [Investor App]
      │                     │
      └──── MERN Platform ──┘
                │
         Risk Engine
                │
         Rule Engine
                │
        Escrow Ledger
                │
        Payout Provider
```

### Major Modules
- Pitch & Bidding Marketplace  
- Escrow Ledger  
- Vendor Verification  
- Tranche Manager  
- Risk Analysis Engine  
- Recovery System  
- Immutable Audit Log

---

## 🔐 Escrow Design

### Virtual Balances
- **Locked Balance** – investor funds waiting for approval  
- **Payable Balance** – approved tranche ready for vendor payment

### Business Rules
- Payout only to **VERIFIED vendors**  
- Tranche requires:
  - invoice / proof  
  - risk below threshold  
  - repayment health  
- On confirmed default → unused balance refunded to investor

---

## 🤖 Risk Analysis Engine

### Signals Used
- Payment delays  
- Autopay failures  
- Inactivity gaps  
- Proof uploads  
- Vendor spending patterns

### Output
- **Risk Score (0–1)**
- Human-readable reason codes

### Policy
- `< 0.5` → Approve  
- `0.5 – 0.7` → Request more proof  
- `> 0.7` → Freeze tranche

---

## 🪜 Recovery Ladder

| Stage | Delay | Action |
|-----|------|--------|
| 0 | ≤2 days | Healthy |
| 1 | 3–7 days | Friendly reminders |
| 2 | 8–21 days | Pause new tranches |
| 3 | 22–45 days | Recovery plan |
| 4 | >45 days | Legal + refund |

> We punish **disappearance**, not difficulty.

---

## 👤 Borrower Experience

- Add **Safe Vendors** (UPI / Bank)  
- Request tranche with invoice  
- View **Trust Health** (Green / Yellow / Red)  
- Autopay + “Need more time” option  
- Clear recovery guidance

---

## 👨‍💼 Investor Experience

- Live usage timeline  
- Vendor invoices & proofs  
- Risk trends  
- Refund protection

---

## 🛠 Tech Stack

**Frontend**
- React + Tailwind  
- WebSockets  
- Charts

**Backend**
- Node.js / Express  
- MongoDB  
- Cron Jobs

**Risk**
- Rules-based MVP  
- XGBoost (future)

**Escrow**
- Ledger engine  
- Payout simulator  
- Blockchain audit (optional)

---

## 🗂 Database Models

- Deal  
- Tranche  
- Vendor  
- PayoutRequest  
- Repayment  
- ActivityEvent

---

## 🔌 API Endpoints

### Funding
`POST /deals/:id/fund`

### Vendors
`POST /vendors/request`  
`POST /vendors/:id/verify`

### Tranches
`POST /tranches/:id/request`  
`POST /tranches/:id/decide`

### Payouts
`POST /payouts/:id/execute`

### Risk
`POST /risk/recompute/:dealId`

---

## 🚦 State Machine

**Tranche:**  
LOCKED → REQUESTED → APPROVED → PAID  
                       ↘ FROZEN

**Deal:**  
PENDING → FUNDED → CLOSED  
                     ↘ DEFAULTED

---

## 🧪 Running the MVP

```bash
git clone <repo>
npm install
npm run dev
```

Uses **payout simulator** (no real gateway required).

---

## 🎯 Impact

### Borrowers
- Access without humiliation  
- Structured growth  
- Digital reputation passport

### Investors
- Controlled risk  
- Transparent usage  
- Social impact with returns

---

## 🧩 Roadmap

- Real payment gateway escrow  
- Survival analysis risk  
- Credit passport  
- Advanced analytics

---

## ✨ One-Line Summary

> **FinVest makes good behaviour the default and misuse impossible.**

---

### Contributors
- FinVest Team

### License
MIT
