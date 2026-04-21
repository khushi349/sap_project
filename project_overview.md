# 📋 Project Overview — SAP Procure-to-Pay (P2P)

---

## 👤 Student Details

| Field | Details |
| --- | --- |
| **Name** | Achala Kumari |
| **Roll Number** | 23052779 |
| **Programme** | B.Tech |
| **Specialization** | Computer Science and Engineering (CSE) |
| **Course** | SAP Data Analytics Engineering |
| **University** | Kalinga Institute of Industrial Technology (KIIT) |

---

## 🏢 Business Background

**Company Name:** NovaPulse Technologies Pvt. Ltd.  
**Industry:** Electronics Components Manufacturing  
**Size:** Mid-sized organisation (fictional, for academic use)  
**Location:** Pune, Maharashtra, India (fictional)

NovaPulse Technologies designs and manufactures printed circuit boards (PCBs) and electronic assemblies for the consumer electronics sector. The company sources raw materials — including IC chips, resistors, capacitors, and wiring components — from a broad network of domestic suppliers.

Before this SAP implementation, the procurement team was managing all purchasing activity manually through spreadsheets and email. This project demonstrates how SAP's Procure-to-Pay process can transform NovaPulse's procurement into a streamlined, automated, and fully traceable operation.

---

## 🎯 Project Scope

This project demonstrates the **complete end-to-end Procure-to-Pay process** within SAP MM (Materials Management) and SAP FI (Financial Accounting). The scope covers:

✅ **Included in Scope:**
- Creation and approval of Purchase Requisitions (PR)
- Raising Requests for Quotation (RFQ) to multiple vendors
- Vendor quote comparison and supplier selection
- Purchase Order (PO) creation and release
- Goods Receipt (GR) confirmation and stock update
- Logistics Invoice Verification (LIV) via 3-way matching
- Automatic outgoing payment execution via F110

❌ **Outside Project Scope:**
- SAP HR / Payroll processes
- Customer-facing sales workflows (Order-to-Cash)
- Warehouse Management System (SAP WM/EWM)
- Connections to real vendor or banking systems

---

## 🗂️ Project Folder Structure

```
sap-p2p-project/
│
├── README.md                          ← Summary and quick reference guide
│
├── docs/
│   ├── project_overview.md            ← THIS FILE — Context and scope
│   └── p2p_process.md                 ← Full step-by-step process guide
│
├── screenshots/
│   ├── SCREENSHOT_GUIDE.md            ← Naming conventions and checklist
│   ├── 01_ME51N_PR_creation.png
│   ├── 02_ME41_RFQ_creation.png
│   ├── 03_ME49_vendor_comparison.png
│   ├── 04_ME21N_PO_creation.png
│   ├── 05_MIGO_goods_receipt.png
│   ├── 06_MIRO_invoice_verification.png
│   ├── 07_F110_payment_run.png
│   └── 08_document_flow.png
│
└── report/
    └── final_report.md                ← Academic report submitted for evaluation
```

---

## 🔄 High-Level Process Flow

```
PROCUREMENT NEED IDENTIFIED
         ↓
[Stage 1] Purchase Requisition (PR)
         Department raises an internal procurement request
         T-Code: ME51N
         ↓
[Stage 2] Request for Quotation (RFQ)
         Quotes invited from shortlisted vendors
         T-Code: ME41
         ↓
[Stage 3] Vendor Evaluation
         Submitted quotes compared; best supplier selected
         T-Code: ME49
         ↓
[Stage 4] Purchase Order (PO)
         Formal order placed with the chosen vendor
         T-Code: ME21N
         ↓
[Stage 5] Goods Receipt (GR)
         Delivered goods confirmed and inventory updated
         T-Code: MIGO
         ↓
[Stage 6] Invoice Verification
         Vendor invoice checked via 3-way match
         T-Code: MIRO
         ↓
[Stage 7] Vendor Payment
         Automatic payment processed and posted
         T-Code: F110
         ↓
CYCLE COMPLETE ✅
```

---

## 🧑‍💼 Key Roles (Fictional Characters)

| Role | Name | Responsibility |
| --- | --- | --- |
| Procurement Manager | Karan Verma | Reviews and approves PRs; releases POs |
| Purchase Executive | Divya Nair | Raises RFQs and manages vendor communication |
| Warehouse Supervisor | Rahul Joshi | Posts Goods Receipts using MIGO |
| Finance Manager | Pooja Mehta | Verifies invoices and executes payment runs in F110 |
| Selected Vendor | Alpha Electronics Pvt. Ltd. | Supplies IC Chips as per Purchase Order |

---

## 💡 Key SAP Concepts Applied

| Concept | Description |
| --- | --- |
| **Vendor Master** | Centralised SAP record containing vendor details — payment terms, bank info, address |
| **Material Master** | Master data record for each material covering price, unit of measure, and storage info |
| **Plant** | An operational unit in SAP where goods are procured, received, and stored |
| **Storage Location** | A specific physical area within a plant designated for stock storage |
| **Document Flow** | SAP feature that links all related documents — PR, PO, GR, Invoice, Payment — in a traceable chain |
| **3-Way Match** | A validation check ensuring that PO, GR, and Invoice values align before payment is released |
| **GR/IR Account** | A clearing account used to reconcile the Goods Receipt and Invoice Receipt in MM and FI |
| **Movement Type 101** | The SAP movement type used in MIGO to post a Goods Receipt against a Purchase Order |

---

## 📅 Project Timeline

| Phase | Task | Status |
| --- | --- | --- |
| Week 1 | Research P2P theory and SAP module overview | ✅ Done |
| Week 2 | Set up vendor master and material master in SAP | ✅ Done |
| Week 3 | Execute Stages 1–4 (PR, RFQ, Evaluation, PO) | ✅ Done |
| Week 4 | Execute Stages 5–7 (GR, Invoice Verification, Payment) | ✅ Done |
| Week 5 | Verify document flow and capture screenshots | ✅ Done |
| Week 6 | Write final report and organise the repository | ✅ Done |

---

## 🏫 Academic Disclaimer

This project was developed purely for academic purposes as part of the **SAP Data Analytics Engineering** course at **Kalinga Institute of Industrial Technology (KIIT)**. All company names, vendor details, financial figures, and personnel names used throughout are entirely fictional. No real SAP production environment or live financial data has been used.

---

*Prepared by: **Achala Kumari** | Roll No: 23052779 | B.Tech CSE | KIIT University | 2025–26*
