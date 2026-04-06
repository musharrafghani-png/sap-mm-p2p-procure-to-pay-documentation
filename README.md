# 🔄 End-to-End Procure-to-Pay (P2P) Process Flow

## Overview

The Procure-to-Pay (P2P) cycle in SAP MM covers the complete procurement process from identifying a need for materials or services through to the final payment to the vendor. This document outlines each step of the P2P process as executed during the SAP MM Consultant Trainee project at Willsys Technologies.

---

## Process Steps

### Step 1 — Purchase Requisition (PR)
**T-Code: ME51N**

A Purchase Requisition is the starting point of the P2P cycle. It is an internal document that communicates the need to purchase goods or services.

**Key Fields:**
- Material Number / Service Description
- Required Quantity and Unit of Measure
- Required Delivery Date
- Plant and Storage Location
- Account Assignment (Cost Center / Project)

**Outcome:** PR is created and sent for approval based on value thresholds.

---

### Step 2 — Purchase Order (PO)
**T-Code: ME21N**

Once the PR is approved, a Purchase Order is created and sent to the vendor. This is a legally binding document.

**Key Fields:**
- Vendor Number and Name
- Item Details (Material, Quantity, Price)
- Delivery Date and Shipping Instructions
- Payment Terms (e.g., ZB14 — 14 Days Net)
- Company Code and Purchasing Organization

**Outcome:** PO is transmitted to vendor. Vendor confirms and ships goods.

---

### Step 3 — Goods Receipt (GR)
**T-Code: MIGO, Movement Type: 101**

When goods arrive at the plant, a Goods Receipt is posted in SAP to record the physical arrival of materials against the PO.

**Key Fields:**
- PO Reference Number
- Actual Quantity Received
- Storage Location
- Batch Number (if applicable)

**Automatic FI Posting:**
- Debit: Stock / Inventory Account
- Credit: GR/IR Clearing Account

**Outcome:** Stock levels are updated. GR/IR clearing account is credited.

---

### Step 4 — Invoice Verification (IR)
**T-Code: MIRO**

The vendor submits an invoice. SAP performs a three-way match — PO quantity and price vs GR quantity vs invoice values.

**Tolerance Checks:**
- Price variance: Maximum allowed deviation from PO price
- Quantity variance: Invoice qty must match GR qty
- Date variance: Invoice date vs delivery date

**Automatic FI Posting (on successful match):**
- Debit: GR/IR Clearing Account
- Credit: Vendor Payables Account

**Outcome:** GR/IR clearing account is debited and cleared. Vendor liability is posted.

---

### Step 5 — GR/IR Reconciliation
**T-Code: MR11**

GR/IR reconciliation ensures that all goods received have matching invoices and vice versa. Unmatched items are identified and resolved.

**Types of GR/IR items:**
- GR without IR: Goods received, invoice not yet posted (common — needs follow-up with vendor)
- IR without GR: Invoice posted, goods not yet received (exception — possible error)

**Outcome:** All items matched and GR/IR clearing account is balanced to zero.

---

### Step 6 — Vendor Payment (FI)
**T-Code: F110 (handled by Finance team)**

Once invoice is verified and approved, the Finance team processes payment to the vendor via the automatic payment program.

**Automatic FI Posting:**
- Debit: Vendor Payables Account
- Credit: Bank / Cash Account

**Outcome:** Vendor is paid. P2P cycle is complete.

---

## P2P Flow Summary

| Step | T-Code | Document Created | FI Impact |
|---|---|---|---|
| Purchase Requisition | ME51N | PR Document | None |
| Purchase Order | ME21N | PO Document | None |
| Goods Receipt | MIGO (101) | Material Document + Accounting Doc | Dr. Stock / Cr. GR-IR |
| Invoice Verification | MIRO | Invoice Document + Accounting Doc | Dr. GR-IR / Cr. Vendor |
| GR/IR Reconciliation | MR11 | Clearing Document | Clears GR-IR Account |
| Vendor Payment | F110 | Payment Document | Dr. Vendor / Cr. Bank |

---

*Documented by: Musharraf Ghani Raza — SAP MM Consultant Trainee, Willsys Technologies (Jul 2023 – Jan 2024)*
