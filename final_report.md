# 📄 SAP Procure-to-Pay (P2P) — Final Academic Report

---

## 🧾 Student Information

| Field | Details |
| --- | --- |
| **Name** | Achala Kumari |
| **Roll Number** | 23052779 |
| **Programme** | B.Tech |
| **Specialization** | Computer Science and Engineering (CSE) |
| **Course** | SAP Data Analytics Engineering |
| **University** | Kalinga Institute of Industrial Technology (KIIT) |
| **Academic Year** | 2025–26 |

---

## 1. 📌 Introduction

### 1.1 Background

Modern enterprises operate in environments where speed, accuracy, and transparency are non-negotiable. To meet these demands, organisations across industries have adopted Enterprise Resource Planning (ERP) systems that centralise and automate core business functions. SAP, as the leading ERP provider worldwide, is the platform of choice for managing procurement, finance, HR, logistics, and more across thousands of companies globally.

At the heart of SAP's procurement capabilities lies the **Procure-to-Pay (P2P)** cycle — a structured, end-to-end workflow that begins when a business unit identifies a requirement for goods or services and concludes only when the vendor has received full payment. This report documents the complete implementation of the P2P cycle using SAP Materials Management (MM) and Financial Accounting (FI), carried out as part of the **SAP Data Analytics Engineering** programme at **Kalinga Institute of Industrial Technology (KIIT)**.

### 1.2 Project Context

A fictitious electronics company — **NovaPulse Technologies Pvt. Ltd.** — has been created to provide a realistic business context for this project. All vendors, materials, transaction values, and employee names referenced herein are entirely hypothetical and intended solely for academic illustration.

---

## 2. 🧩 Business Problem

NovaPulse Technologies Pvt. Ltd. was conducting all of its procurement operations through informal, manual methods — a combination of Excel spreadsheets, email threads, and verbal approvals. Over time, this unstructured approach gave rise to several significant operational challenges:

- **No real-time tracking:** The procurement team lacked visibility into the status of active purchase orders, pending deliveries, and outstanding approvals at any given time.
- **Duplicate vendor payments:** In the absence of automated invoice matching, the finance team occasionally settled the same vendor bill more than once, resulting in financial losses.
- **Slow approval cycles:** Purchase requests circulated through email inboxes, causing bottlenecks whenever approvers were travelling or unavailable.
- **Disorganised vendor records:** Supplier data was scattered across individual files maintained by different team members, making fair vendor comparison difficult.
- **No audit trail:** Without a centralised system, it was impossible to trace any payment back to the original procurement request — a critical compliance gap.

**Proposed Solution:** Adopt SAP MM's Procure-to-Pay framework to replace manual workflows with an automated, traceable, and integrated procurement system that connects purchasing with financial accounting in real time.

---

## 3. 🎯 Project Objectives

The following goals were defined at the outset of this project:

1. Develop a comprehensive understanding of the SAP P2P cycle and its role in enterprise procurement.
2. Successfully execute all seven P2P stages using the appropriate SAP transaction codes.
3. Establish a full document chain — from Purchase Requisition to Vendor Payment — within SAP.
4. Demonstrate the integration between SAP MM and SAP FI throughout the procurement workflow.
5. Examine how 3-way matching safeguards against invoice discrepancies and payment errors.
6. Document the entire process with clear explanations, tables, and supporting evidence.

---

## 4. 🔧 SAP Modules & Tools Used

| Module | Full Name | Purpose |
| --- | --- | --- |
| **MM** | Materials Management | Manages the purchasing process, vendor master, goods receipt, and inventory |
| **FI** | Financial Accounting | Handles invoice verification, accounts payable entries, and payment execution |

**SAP System Used:** SAP ECC 6.0 / SAP S/4HANA (sandbox training environment)

**Transaction Codes Used:**

| T-Code | Transaction | Stage |
| --- | --- | --- |
| ME51N | Create Purchase Requisition | Stage 1 |
| ME41 | Create Request for Quotation | Stage 2 |
| ME49 | Quotation Price Comparison | Stage 3 |
| ME21N | Create Purchase Order | Stage 4 |
| MIGO | Post Goods Receipt | Stage 5 |
| MIRO | Logistics Invoice Verification | Stage 6 |
| F110 | Automatic Outgoing Payment | Stage 7 |

---

## 5. 🔄 Step-by-Step Process Implementation

### Stage 1 — Purchase Requisition | T-Code: ME51N

A Purchase Requisition (PR) is the formal starting point of the procurement cycle. It is an internal document — never shared with vendors — through which a department communicates its material requirements to the purchasing team.

**Steps taken:**
- Opened transaction ME51N in SAP
- Entered the required material, quantity, expected delivery date, and requesting plant
- Saved the document — SAP auto-generated a unique PR number

**Input Details:**
| Field | Value |
| --- | --- |
| Material | IC Chips (Electronic Components) |
| Required Quantity | 500 units |
| Requesting Plant | NovaPulse Technologies – Plant 2001 |
| Storage Location | WH01 – Central Warehouse |

**Outcome:** PR raised and released internally for the next stage of processing.

---

### Stage 2 — Request for Quotation | T-Code: ME41

With the PR in place, the procurement team invited competitive quotes from multiple suppliers by raising a Request for Quotation (RFQ).

**Steps taken:**
- Used ME41 to create RFQs linked to the approved PR
- Assigned three vendors from the Vendor Master
- Set a quotation submission deadline

**Vendors Contacted:**
| Vendor Code | Supplier Name |
| --- | --- |
| V2001 | Alpha Electronics Pvt. Ltd. |
| V2002 | Bharat Components Ltd. |
| V2003 | NovaTech Supplies |

**Outcome:** RFQs issued to all three vendors via SAP's output management system.

---

### Stage 3 — Vendor Evaluation | T-Code: ME49

Once vendors submitted their quotations, the responses were entered into SAP and compared using the Price Comparison List (ME49).

**Comparison Result:**

| Vendor | Unit Price (INR) | Lead Time | Outcome |
| --- | --- | --- | --- |
| Alpha Electronics Pvt. Ltd. | Rs. 450 | 7 days | ✅ Selected |
| Bharat Components Ltd. | Rs. 480 | 10 days | ❌ Rejected |
| NovaTech Supplies | Rs. 510 | 5 days | ❌ Rejected |

**Outcome:** Alpha Electronics Pvt. Ltd. selected as the preferred vendor based on best pricing. Remaining quotations formally declined in SAP.

---

### Stage 4 — Purchase Order | T-Code: ME21N

A Purchase Order (PO) is the official, legally binding document issued to the selected vendor to confirm the order.

**PO Details:**
| Field | Value |
| --- | --- |
| Vendor | Alpha Electronics Pvt. Ltd. (V2001) |
| Material | IC Chips |
| Quantity | 500 units @ Rs. 450 each |
| Total PO Value | Rs. 2,25,000 |
| Payment Terms | Net 30 days |

**Outcome:** Purchase Order created and dispatched. SAP assigned a unique PO number for tracking.

---

### Stage 5 — Goods Receipt | T-Code: MIGO

Upon delivery of the ordered goods, the warehouse team confirmed receipt in SAP using T-Code MIGO.

**Steps taken:**
- Opened MIGO with Movement Type 101 (Goods Receipt against PO)
- Verified actual delivery against PO quantity
- Posted the GR entry — inventory and accounting entries updated automatically

**GR Details:**
| Field | Value |
| --- | --- |
| Delivered Quantity | 500 units (full order fulfilled) |
| Storage Location | WH01 – Central Warehouse |
| Accounting Impact | Inventory account debited; GR/IR clearing account credited |

**Outcome:** Goods receipt confirmed. Stock levels updated in real time.

---

### Stage 6 — Invoice Verification | T-Code: MIRO

The vendor submitted an invoice after delivery. SAP's 3-way matching mechanism validated the invoice against the PO and GR before permitting payment.

**3-Way Match Verification:**

| Document | Amount (INR) |
| --- | --- |
| Purchase Order | Rs. 2,25,000 |
| Goods Receipt | Rs. 2,25,000 |
| Vendor Invoice | Rs. 2,25,000 |
| **Verification Result** | ✅ **All Three Match — Cleared** |

**Outcome:** Invoice posted successfully. An Accounts Payable entry automatically created in FI, recording the vendor liability.

---

### Stage 7 — Vendor Payment | T-Code: F110

The final stage involved releasing the payment to the vendor via SAP's Automatic Payment Programme.

**Steps taken:**
- Configured the F110 payment run — set company code, payment date, and vendor selection
- Generated the payment proposal and verified line items
- Executed the payment run to disburse funds

**Payment Details:**
| Field | Value |
| --- | --- |
| Payee | Alpha Electronics Pvt. Ltd. |
| Payment Amount | Rs. 2,25,000 |
| Payment Mode | NEFT / Bank Transfer |
| Payment Date | As per Net 30 terms |

**Outcome:** Payment released and posted. Vendor account fully cleared. The P2P cycle was completed in full.

---

## 6. 📊 Document Flow Summary

Every stage in the P2P cycle produces a linked SAP document, forming an unbroken, traceable chain:

```
Purchase Requisition (ME51N)
        ↓
Request for Quotation (ME41)
        ↓
Vendor Quotation Comparison (ME49)
        ↓
Purchase Order (ME21N)
        ↓
Goods Receipt (MIGO)
        ↓
Invoice Verification (MIRO)
        ↓
Vendor Payment (F110)
```

This chain is fully visible within SAP's Document Flow feature, accessible directly from the Purchase Order.

---

## 7. 🔗 SAP MM and FI Integration

A key strength of SAP ERP is the seamless, automatic data flow between modules. Throughout this P2P cycle:

| Transaction Event | Impact in MM | Impact in FI |
| --- | --- | --- |
| Goods Receipt posted (MIGO) | Stock quantity increases in the plant | Inventory account debited; GR/IR account credited |
| Invoice verified (MIRO) | PO history and open items updated | Vendor liability created in Accounts Payable |
| Payment executed (F110) | No MM impact | Vendor account cleared; Bank account debited |

This tight coupling means procurement and finance data are always synchronised — no manual journal entries or reconciliation are required.

---

## 8. 📚 Key Learnings

Through this project, I achieved the following:

1. **Understood the full P2P lifecycle** — from the first internal request to the final vendor payment — in an ERP context.
2. **Gained practical exposure** to executing SAP MM and FI transactions: ME51N, ME41, ME49, ME21N, MIGO, MIRO, and F110.
3. **Appreciated the 3-way matching mechanism** as a built-in financial control that prevents erroneous or duplicate payments.
4. **Explored MM–FI integration** and understood how a single posting simultaneously updates both procurement and accounting records.
5. **Recognised the compliance value** of SAP's document flow, which creates an automatic audit trail across the entire transaction chain.
6. **Connected ERP theory with practice** through a realistic, scenario-based implementation exercise.

---

## 9. 🚀 Recommendations & Future Enhancements

Based on this project, the following improvements are suggested for a more advanced implementation:

- **Vendor Self-Service via SAP SRM:** Allow suppliers to log into a portal and submit quotations and invoices directly, reducing manual data entry.
- **SAP Fiori Apps:** Replace traditional GUI screens with modern, mobile-responsive Fiori applications for approvals and monitoring.
- **Automated Approval Workflows:** Use SAP Business Workflow to route PRs and POs to designated approvers based on order value and category.
- **Procurement Analytics:** Integrate SAP Analytics Cloud (SAC) to generate live dashboards tracking KPIs like PO cycle time and vendor performance.
- **EDI Integration:** Enable Electronic Data Interchange (EDI) for automated PO transmission and invoice receipt from key vendors.
- **S/4HANA Migration:** Upgrade to SAP S/4HANA to leverage the Universal Journal, real-time analytics, and a simplified data model.

---

## 10. 🏁 Conclusion

This project has successfully demonstrated the complete Procure-to-Pay cycle in SAP, covering all seven stages from Purchase Requisition to Vendor Payment. By using a realistic business scenario centred on NovaPulse Technologies Pvt. Ltd., each step was carried out with the appropriate SAP T-Codes and fully documented.

The project reinforced how SAP transforms a traditionally fragmented procurement process into a structured, automated, and audit-ready workflow. The 3-way matching mechanism, automatic cross-module postings, and end-to-end document traceability together demonstrate why SAP remains the gold standard in enterprise procurement management.

Completing this project has significantly strengthened my understanding of SAP MM, SAP FI, and the end-to-end P2P domain — skills that are directly applicable in roles such as SAP Functional Consultant, ERP Business Analyst, and Procurement Operations Specialist.

---

## 11. 📖 References

1. SAP Help Portal — Materials Management (MM) Documentation: https://help.sap.com
2. SAP Learning Hub — Procure-to-Pay Process Fundamentals
3. Coupa Software, "What is Procure-to-Pay?" — Industry Reference
4. KIIT University — SAP Data Analytics Engineering Course Material (2025–26)
5. SAP Press — *Configuring Materials Management in SAP ERP* (Reference Textbook)

---

*Report submitted by: **Achala Kumari** | Roll No: 23052779 | B.Tech CSE | KIIT University | 2025–26*
