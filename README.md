# 🏦 LendPro LMS — Complete Loan Management System

A fully functional, production-grade **Loan Management System** built with pure HTML, CSS & JavaScript. White & Green theme. No frameworks, no dependencies — just one file!

---

## 🔁 Complete Workflow

```
Step 1 → Create Customer
Step 2 → Create Loan (linked to customer)
Step 3 → Disbursement (loan goes active)
Step 4 → EMI Schedule (view amortization)
Step 5 → Repayment (regular EMI)
Step 6 → Part Payment (reduce principal)
Step 7 → Pay Charges (settle penalties)
Step 8 → Add Charge (add penalty/bounce)
Step 9 → Transactions (full history)
Step 10 → Pre-Closure (early settlement)
Step 11 → Foreclosure (NPA/legal closure)
```

---

## 📋 All Modules

### 👤 Create Customer (4-Step Wizard)
- **Step 1** — Personal Info (name, DOB, gender, mobile, address)
- **Step 2** — KYC & Documents (PAN, Aadhaar, CIBIL, file uploads)
- **Step 3** — Financial & Employment (income, bank details, IFSC)
- **Step 4** — Review & Submit (confirm all details)

### 📝 Create Loan (4-Step Wizard)
- **Step 1** — Loan Details (customer, product, amount, tenure, rate) + **Live EMI Calculator**
- **Step 2** — Collateral & Guarantor (property, gold, vehicle, FD)
- **Step 3** — Charges & Fees (processing fee, penalties, stamp duty)
- **Step 4** — Review & Submit

### 💳 Repayment
- Select loan → view due summary (EMI, principal, interest, overdue)
- Enter payment date, amount, mode (NEFT/UPI/Cash/ECS)
- Records transaction automatically

### 💰 Part Payment
- Partial prepayment to reduce outstanding principal
- Choose: reduce EMI amount OR reduce tenure
- **Before/After comparison** table

### 📑 Pay Charges
- View all outstanding charges on a loan
- Checkbox selection for individual charges
- Auto-calculates total selected amount

### ➕ Add Charge
- Add Late Payment / Bounce / Legal / CERSAI / Insurance charges
- Waiver and GST options included

### 📅 EMI Schedule
- Full amortization table (opening balance, EMI, principal, interest, closing balance)
- Color-coded: ✅ Paid | 🟡 Due | 🔴 Overdue | ⬜ Upcoming
- Export to Excel option

### 📒 Transaction History
- All payments across all loans
- Filter by loan, payment type, date range
- Export option

### ⚡ Pre-Closure
- Auto-calculates: Outstanding + Accrued Interest + Penalty (2%) + Charges
- Waiver options (full/partial — manager approval)
- Loan marked as Pre-Closed after confirmation

### 🔒 Foreclosure
- Only for overdue/NPA loans
- Calculates: Outstanding + Interest + Penal Interest (18%) + Legal Charges
- DPD (Days Past Due) auto-calculated
- Requires Approving Authority selection
- Loan marked as Foreclosed (irreversible)

---

## ✨ Features

| Feature | Details |
|---|---|
| 🧮 Live EMI Calculator | Real-time calculation as you type amount/tenure/rate |
| 📊 Amortization Schedule | Accurate reducing balance EMI schedule |
| 🔄 Before/After Comparison | Part payment impact preview |
| ✅ Step Wizards | 4-step guided flows for Customer & Loan creation |
| 💾 In-memory Data | All created records persist during session |
| 🎯 Success Modals | Reference ID shown after every transaction |
| 🔔 Toast Notifications | Real-time feedback |
| 📱 Mobile Responsive | Works on phones and tablets |
| 🎨 White & Green Theme | Clean, professional banking UI |

---

## 🏦 Loan Products Supported

| Product | Default Rate |
|---|---|
| Personal Loan | 13.5% p.a. |
| Home Loan | 9.2% p.a. |
| Business Loan | 16.0% p.a. |
| Vehicle Loan | 11.5% p.a. |
| Education Loan | 10.5% p.a. |
| Gold Loan | 8.0% p.a. |
| Micro Finance | 22.0% p.a. |

---

## 🚀 Live App

👉 [Open LMS App](https://padmaraman2000.github.io/lms-complete/)

---

## 🛠️ Run Locally

```bash
# No install needed — just open in browser!
open index.html
```

Or use **Live Server** in VS Code for hot reload.

---

## 📁 Project Structure

```
lms-complete/
└── index.html    ← Entire app in one file!
└── README.md     ← This file
```

---

## 🔑 Demo Data (Pre-loaded)

| Customer ID | Name | CIBIL | Status |
|---|---|---|---|
| CUST-001 | Arjun Kumar | 742 | Active |
| CUST-002 | Meera Nair | 710 | Active |
| CUST-003 | Ravi Shankar | 590 | Overdue |
| CUST-004 | Priya Devi | 780 | Active |
| CUST-005 | Suresh Babu | 660 | No Loan |

| Loan ID | Customer | Product | Amount | Status |
|---|---|---|---|---|
| LN-2024-001 | Arjun Kumar | Personal Loan | ₹5,00,000 | Active |
| LN-2024-002 | Meera Nair | Home Loan | ₹8,50,000 | Active |
| LN-2024-003 | Ravi Shankar | Business Loan | ₹2,00,000 | Overdue |
| LN-2024-004 | Priya Devi | Home Loan | ₹15,00,000 | Active |

---

## 📜 License

MIT — Free to use, modify, and share.

---

## 🙏 Built With

- Pure HTML5, CSS3, JavaScript (ES6+)
- Google Fonts — DM Sans + Playfair Display + JetBrains Mono
- Zero external dependencies
- Single file deployment
