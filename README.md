# 🛒 SAP Procure-to-Pay (P2P) — Complete Purchasing Workflow

> A capstone project on SAP MM showcasing the full Procure-to-Pay cycle implemented using SAP ERP systems.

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

## 📌 About This Project

The Procure-to-Pay (P2P) cycle is one of the backbone processes of any business organisation. It begins when a company recognises the need for a product or service and ends only after the vendor has been paid. This project walks through the entire P2P workflow using SAP's Materials Management (MM) and Financial Accounting (FI) modules in an ERP setting.

A fictitious mid-sized electronics firm — **NovaPulse Technologies Pvt. Ltd.** — serves as the business backdrop for all demonstrations and documentation in this project.

---

## 🧩 Business Challenge

NovaPulse Technologies was handling all procurement tasks through manual methods — spreadsheets, phone calls, and unstructured email chains. This gave rise to a number of operational problems:

* No live tracking of purchase orders or incoming deliveries
* Vendors were occasionally paid twice due to absence of automated invoice checks
* Procurement approvals were slow and inconsistent without a defined workflow
* Supplier information was scattered, making vendor evaluation unreliable

The aim of this project is to demonstrate how SAP MM's P2P cycle can resolve these inefficiencies by digitising and automating the entire purchasing process.

---

## 🎯 Project Goals

* Build a thorough understanding of each stage in the SAP P2P cycle
* Execute all transactions using the correct SAP T-Codes
* Trace the full document flow from Purchase Requisition through to Payment
* Demonstrate real-time data exchange between SAP MM and SAP FI
* Present the project clearly as an academic and professional reference document

---

## 🔧 SAP Modules Covered

| Module | Full Name | Role in This Project |
| --- | --- | --- |
| **MM** | Materials Management | Manages purchasing, vendor selection, and goods receipt |
| **FI** | Financial Accounting | Handles invoice processing and outgoing vendor payments |

---

## 🔄 Process Flow Diagram

```
[Procurement Need Arises]
         |
         v
 ┌───────────────────┐
 │  Purchase         │  T-Code: ME51N
 │  Requisition (PR) │  (Internal demand document raised)
 └────────┬──────────┘
          |
          v
 ┌───────────────────┐
 │  Request for      │  T-Code: ME41
 │  Quotation (RFQ)  │  (Quotes invited from shortlisted vendors)
 └────────┬──────────┘
          |
          v
 ┌───────────────────┐
 │  Vendor           │  T-Code: ME49
 │  Evaluation       │  (Quotes assessed, best vendor chosen)
 └────────┬──────────┘
          |
          v
 ┌───────────────────┐
 │  Purchase Order   │  T-Code: ME21N
 │  (PO)             │  (Official order issued to selected vendor)
 └────────┬──────────┘
          |
          v
 ┌───────────────────┐
 │  Goods Receipt    │  T-Code: MIGO
 │  (GR)             │  (Delivery confirmed and goods booked in)
 └────────┬──────────┘
          |
          v
 ┌───────────────────┐
 │  Invoice          │  T-Code: MIRO
 │  Verification     │  (3-way match: PO vs GR vs Invoice)
 └────────┬──────────┘
          |
          v
 ┌───────────────────┐
 │  Vendor Payment   │  T-Code: F110
 │  (Automatic)      │  (Payment released via automatic payment run)
 └───────────────────┘
```

---

## ✅ Project Highlights

* All 7 stages of the P2P cycle covered in full
* Realistic business scenario built around NovaPulse Technologies
* Complete document linkage across every SAP transaction
* Clear demonstration of MM and FI module integration
* Each transaction step documented with explanation
* Written in accessible, academic-friendly language

---

## 📋 Transaction Summary

| Stage | Activity | T-Code | SAP Module |
| --- | --- | --- | --- |
| 1 | Purchase Requisition | ME51N | MM |
| 2 | Request for Quotation | ME41 | MM |
| 3 | Vendor Evaluation | ME49 | MM |
| 4 | Purchase Order | ME21N | MM |
| 5 | Goods Receipt | MIGO | MM |
| 6 | Invoice Verification | MIRO | FI/MM |
| 7 | Vendor Payment | F110 | FI |

---

## 🖼️ Screenshot Reference

All transaction screenshots are saved in the `/screenshots` directory following the naming convention below:

| File Name | What It Shows |
| --- | --- |
| `01_ME51N_PR_creation.png` | PR creation screen with item details |
| `02_ME41_RFQ_creation.png` | RFQ raised with vendor assignments |
| `03_ME49_vendor_comparison.png` | Price comparison across all vendors |
| `04_ME21N_PO_creation.png` | Purchase Order with line items and pricing |
| `05_MIGO_goods_receipt.png` | Goods Receipt entry confirmation |
| `06_MIRO_invoice_verification.png` | Invoice posting with 3-way match result |
| `07_F110_payment_run.png` | Automatic payment run output screen |
| `08_document_flow.png` | Full SAP document flow chain |

---

## 📚 What I Learned

By working through this project, I was able to:

* Understand how an ERP system manages procurement from start to finish
* Execute key SAP MM transactions with accuracy and confidence
* Appreciate how MM and FI modules are interconnected in real time
* Follow the document trail from PR all the way to vendor payment
* Recognise the value of 3-way matching in preventing payment errors

---

## 🚀 Scope for Future Work

* Integrate **SAP SRM** to allow vendors to submit quotes through a self-service portal
* Set up **automated batch jobs** for goods receipt posting
* Deploy **SAP Fiori apps** to enable mobile-based approvals and monitoring
* Build **procurement dashboards** using SAP Analytics Cloud or S/4HANA Embedded Analytics
* Configure **SAP Business Workflow** for structured PR and PO approval routing

---

## 📁 Repository Structure

```
sap-p2p-project/
│── README.md                   ← Project summary (you are here)
│── docs/
│    ├── project_overview.md    ← Business scenario and project scope
│    ├── p2p_process.md         ← Detailed step-by-step process walkthrough
│── screenshots/                ← SAP transaction screenshots
│── report/
│    ├── final_report.md        ← Complete academic submission report
```

---

## 🏫 Academic Disclaimer

This project has been prepared as part of the SAP Data Analytics Engineering course at KIIT University. All organisations, vendors, and financial data referenced are entirely fictitious and used solely for academic demonstration.

---

*Prepared with dedication by Achala Kumari | KIIT University | 2025–26*

---

**Author:** Achala Kumari  
**Roll No:** 23052779  
**KIIT University**
