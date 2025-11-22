
# Functional Specification Document (FSD) - IndiBank LOS

**Project Name:** IndiBank Loan Origination System (LOS)  
**Version:** 1.1  
**Document Date:** October 2023  
**Target Audience:** QA Team, Developers, Business Analysts

---

## 1. Executive Summary
IndiBank LOS is a web-based application designed to manage the end-to-end retail and SME lending lifecycle. It covers the journey from Prospect Creation (Lead Generation) to Disbursal, adhering to Indian banking standards and RBI guidelines. The system supports Role-Based Access Control (RBAC) to ensure data security and workflow integrity.

---

## 2. User Roles & Access Matrix

The system implements 6 distinct roles. Test cases must verify that users cannot access tabs or actions outside their permission set.

| Role | Username (Default) | Password | Key Responsibilities | Accessible Tabs |
| :--- | :--- | :--- | :--- | :--- |
| **Admin** | `rahul` | `password` | System oversight, Deviation approvals. | All Tabs (Read/Write) |
| **Manager** | `vikas` | `password` | Team oversight, Bulk Assignments, Deviations. | All Tabs (View), Deviations (Edit) |
| **QDE Officer** | `amit` | `password` | Data Entry, KYC, Document Collection. | Prospect, QDE, Collateral, DDE, Docs |
| **Field Investigator** | `vikram` | `password` | Physical verification of address/business. | FI (Edit), Others (View/Hidden) |
| **Underwriter** | `priya` | `password` | Credit assessment, CIBIL analysis, BRE, CAM. | UW, Deviations (Edit), Others (View) |
| **Sanctions Officer** | `neha` | `password` | Sanction Letter, Repayment setup, Disbursal. | Sanction, Repayment, Disburse (Edit) |

---

## 3. System Modules & Functional Requirements

### 3.1 Authentication
*   **Login:** Users must log in with valid credentials.
*   **Hashing:** Passwords are hashed using BCrypt (verify via DB inspection if possible, or valid login tests).
*   **Session:** JWT-based session simulation.
*   **Auto-Logout:** System should alert and logout after 5 minutes of inactivity.

### 3.2 Dashboard
*   **Stats Cards:** Displays Total Applications, Total Value, Pending Actions, and Disbursed count.
*   **Charts:**
    *   *Funnel Chart:* Visualizes lead flow by stage.
    *   *Pie Chart:* Visualizes Product Mix.
*   **Lead Table:**
    *   Lists leads with: Ref ID, Name, Type, Amount, Stage, TAT (Days), Action button.
    *   **TAT Color Coding:** Green (<2 days), Amber (3-5 days), Red (>5 days).
    *   **Search:** Filter by Name or Lead ID.
    *   **Filter:** Filter by Lead Stage.
    *   **Views:** Toggle between "All Leads", "My Queue", and "FI Calendar".
*   **Manager View:** 
    *   **Bulk Selection:** Checkboxes appear for Managers/Admins.
    *   **Bulk Assign:** "Assign Selected" button opens modal to transfer leads to Officers.
*   **Export:** "Export MIS" button downloads a CSV file of currently filtered leads.

### 3.3 Prospect Creation (Stage: NEW)
*   **Objective:** Capture basic KYC to check eligibility and duplicates.
*   **Fields:**
    *   *Customer Category:* Name, Type (Ind/Non-Ind), Mobile (10-digit validation), DOB.
    *   *Identification:* PAN (Regex: `[A-Z]{5}[0-9]{4}[A-Z]{1}`), Aadhaar.
*   **Features:**
    *   **OCR Simulation:** Uploading a file auto-fills Name, DOB, and PAN.
    *   **E-KYC Verification:** "Verify" buttons for PAN/Aadhaar simulate API checks (NSDL/UIDAI).
    *   **Dedupe Check:** On "Save", system checks existing DB for matching PAN/Mobile.
        *   *Match Found:* Shows Dedupe Modal with score. User can "Proceed Anyway" or Cancel.
        *   *No Match:* Lead created, moves to QDE.

### 3.4 QDE & DDE (Quick/Detailed Data Entry)
*   **QDE Tab:**
    *   *Product Selection:* Home Loan, Personal Loan, etc.
    *   *Financials:* Requested Loan, Tenure, Net Income, Obligations.
*   **Collateral Tab (Conditional):**
    *   *Condition:* Visible ONLY if Product contains "Home Loan".
    *   *Fields:* Property Type, Address, Market Value.
*   **DDE Tab:**
    *   *Banking:* Bank Name, Account No, IFSC, Account Type.

### 3.5 Document Collection (Stage: DOCS)
*   **Features:**
    *   File Upload simulation for App Form, PAN, Aadhaar, Income Proof, Bank Stmt.
    *   **Preview:** Clicking the eye icon opens a preview modal.
    *   **Delete:** Removing a file clears the entry.

### 3.6 Field Investigation (Stage: FI)
*   **Role:** FI Officer Only.
*   **Fields:** Agency Name, Visit Date, Address Confirmed (Yes/No), Neighbour Check, Verdict.
*   **Geo-Tagging:** "Capture" button simulates fetching Lat/Long coordinates.
*   **Calendar View:** In Dashboard, FI visits are plotted on a calendar based on `Visit Date`.

### 3.7 Underwriting (Stage: UW)
*   **Role:** Underwriter Only.
*   **Key Actions:**
    *   **CIBIL Check:** Input Score.
        *   *Badge:* Green (>750), Amber (700-750), Red (<650).
    *   **LTV Calculation:** (For Home Loans) Auto-calculates Loan-to-Value %.
        *   *Warning:* If LTV > 90%, distinct warning shown.
    *   **Run BRE (Business Rule Engine):**
        *   Calculates FOIR (Fixed Obligation to Income Ratio).
        *   Determines Risk Band (Low/Med/High).
        *   Output: Decision (APPROVE/REFER/REJECT) + Reasons.
        *   *Apply:* Can copy BRE recommended loan amount to Sanction tab.
    *   **Generate CAM:** Creates a printable "Credit Appraisal Memo".
    *   **Raise Query:** Can send lead back to QDE/FI for clarification.

### 3.8 Deviation Management
*   **Workflow:**
    1.  UW raises a deviation (e.g., "Income Variance"). Status: PENDING.
    2.  System blocks Sanction until deviation is closed.
    3.  Admin/Manager views "Pending Approvals".
    4.  Action: Approve (Green badge) or Reject (Red badge).

### 3.9 Sanctioning (Stage: SANCTION)
*   **Role:** Sanctions Officer.
*   **Fields:** Sanctioned Amount, ROI, Tenure, Processing Fee.
*   **EMI Calculator:** Button to calculate monthly installment.
*   **Amortization:** Button to view month-on-month schedule.
*   **Sanction Letter:**
    *   "Generate Letter" button (enabled only after EMI calc).
    *   Shows PDF-like modal.
*   **Digital Acceptance:**
    *   "Send OTP" simulates SMS.
    *   "Verify OTP" (Code: `1234`) marks Sanction as Accepted.
    *   Disbursal is locked until Acceptance.

### 3.10 Repayment & Disbursal
*   **Repayment Tab:**
    *   **Penny Drop:** Simulates verification of bank account (Name Match).
    *   **e-Mandate:** Generates UMRN (Unique Mandate Reference Number) for NACH.
*   **Disbursal Tab:**
    *   *Type:* Full or Tranche (Partial).
    *   *Fields:* UTR No, Date, Amount.
    *   *Logic:*
        *   If Type = Tranche & Amount < Sanctioned: Stays in 'DISBURSE' stage.
        *   If Full: Moves to 'CLOSED' stage.

---

## 4. Common Functionalities
*   **Audit Trail:** "History" sidebar logs all user actions (Updates, Stage Changes).
*   **Communication Log:** Logs external events (SMS Sent, Email Sent) separately.
*   **Notifications:** Bell icon shows alerts for Return Applications, Deviations, etc.
*   **Return Application:** Ability to send a case back to a previous stage (e.g., UW -> QDE) with a reason.
*   **Dark Mode:** Toggle available in header.
*   **Responsive:** Hamburger menu on mobile, collapsible sidebar on desktop.

---

## 5. Validation Rules (For Test Cases)

| Field | Validation Rule | Error Message |
| :--- | :--- | :--- |
| **Mobile** | Must be 10 digits, start with 6-9. | "Valid 10-digit Mobile is required" |
| **PAN** | Format: 5 letters, 4 digits, 1 letter (e.g., ABCDE1234F). | "Valid PAN is required" |
| **Age** | Calculated from DOB. Must be >= 18. | N/A (Logic check) |
| **Loan Amount** | Must be > 0. | "Valid Requested Amount is required" |
| **LTV** | (Home Loan) Loan / Market Value <= 90%. | Warning Banner displayed |
| **Sanction** | Cannot proceed without Customer Acceptance. | "Customer must Accept..." |
| **Repayment** | Penny Drop & UMRN mandatory before Disbursal. | "Account verification... is mandatory" |

---
*End of Document*
