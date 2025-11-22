
# 🏦 IndiBank LOS (Loan Origination System)

**IndiBank LOS** is a full-stack, enterprise-grade Loan Origination System built for the Indian Banking sector. It is designed to handle the complete lifecycle of a loan application—from Prospect creation to QDE, Underwriting, Sanctioning, and Final Disbursement.

The system enforces **RBI-style guidelines**, robust **Role-Based Access Control (RBAC)**, and features an integrated **Business Rule Engine (BRE)** for automated risk assessment.

---

## 🚀 Tech Stack

- **Framework:** [Next.js 14](https://nextjs.org/) (App Router)
- **Frontend Library:** React 18
- **Database:** MongoDB (Mongoose ODM)
- **Authentication:** Custom JWT-flow simulation with `bcryptjs` hashing
- **Styling:** Custom CSS Modules (No Tailwind/Bootstrap) for distinct enterprise branding
- **Animations:** Framer Motion
- **Charts:** Recharts
- **State Management:** React Context API

---

## ✨ Key Features

### 1. 🔐 Authentication & RBAC
- **Role-Based Access:** Distinct workflows for Admin, Manager, QDE Officer, Field Investigator (FI), Underwriter (UW), and Sanctions Officer.
- **Permissions Matrix:** Tabs and fields are strictly locked/hidden based on the logged-in user's role.
- **Secure Login:** Passwords are hashed using BCrypt.

### 2. 📝 Prospecting & Onboarding
- **OCR Simulation:** Upload KYC documents (PAN/Aadhaar) to auto-fill customer details.
- **Dedupe Engine:** Checks against the database for existing customers based on PAN/Mobile to prevent duplicate applications.
- **E-KYC Verification:** Simulated NSDL (PAN) and UIDAI (Aadhaar) verification checks.
- **Co-Applicants:** Support for adding multiple co-applicants.

### 3. ⚡ Loan Operations (QDE/DDE/FI)
- **Stage Timeline:** Visual tracking of the loan lifecycle (NEW → QDE → FI → UW → SANCTION → DISBURSE).
- **Field Investigation (FI):** Geo-tagging (Lat/Long capture), Visit Date scheduling, and "My Calendar" view for agents.
- **Document Management:** File upload simulation with preview capability.

### 4. 🧠 Credit Underwriting & BRE
- **Business Rule Engine (BRE):** Auto-calculates:
  - **FOIR** (Fixed Obligation to Income Ratio)
  - **LTV** (Loan to Value for Home Loans)
  - **Risk Band** (Low/Medium/High) based on CIBIL & Income.
- **Credit Appraisal Memo (CAM):** Generates a printable executive summary sheet for the credit committee.
- **Deviation Matrix:** Workflow to Raise, Approve, or Reject policy deviations (e.g., Low CIBIL).
- **Query Management:** Chat-like interface for UWs to return applications to QDEs with queries.

### 5. 💰 Sanction & Disbursal
- **EMI Calculator:** Real-time calculation of EMI based on ROI and Tenure.
- **Amortization Schedule:** Generates month-by-month repayment plans.
- **Sanction Letter:** Auto-generates a formal PDF-style letter.
- **Digital Acceptance:** Simulates Customer OTP verification to accept the Sanction Letter.
- **Repayment (NACH):** Penny Drop verification (₹1 deposit simulation) and UMRN generation.
- **Tranche Disbursement:** Supports partial disbursements for construction-linked loans.

### 6. 📊 Analytics & MIS
- **Dashboard:** Funnel Charts, Product Mix Pies, and TAT (Turn Around Time) tracking.
- **Audit Logs:** Detailed timeline of every action (User, Timestamp, Action).
- **Excel Export:** Download MIS reports in CSV format.
- **Bulk Assignment:** Managers can select multiple leads and assign them to specific officers.

### 7. 🎨 UI/UX
- **Responsive Design:** Fully functional on Desktop, Tablet, and Mobile.
- **Dark Mode:** Integrated theme switcher.
- **Collapsible Sidebar:** For better screen real estate management.

---

## 🛠️ Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/indibank-los.git
    cd indibank-los
    ```

2.  **Install Dependencies:**
    ```bash
    npm install
    ```

3.  **Environment Configuration:**
    Create a `.env.local` file in the root directory:
    ```env
    # Local DB (Recommended for Dev)
    MONGODB_URI=mongodb://localhost:27017/indibank_los
    
    # Or Atlas URI
    # MONGODB_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/indibank
    ```

4.  **Run the Development Server:**
    ```bash
    npm run dev
    ```

5.  **Open in Browser:**
    Visit `http://localhost:3000`

---

## 🔑 Demo Credentials

The application auto-seeds the following users on the first run (Password for all: **password**):

| Role | Username | Permissions |
| :--- | :--- | :--- |
| **Admin** | `rahul` | Full Access (Approvals, Config) |
| **Manager** | `vikas` | View All, Bulk Assignment, Deviations |
| **QDE Officer** | `amit` | Create Prospect, QDE, DDE, Docs |
| **Underwriter** | `priya` | CIBIL, BRE, Deviations, CAM |
| **Field Investigator** | `vikram` | FI Tab, Geo-tagging |
| **Sanctions Officer** | `neha` | Sanction Letter, Disbursal |
| **FCU Officer** | `suresh` | Fraud Checks |

---

## 🔮 Future Scope

This project serves as a robust foundation. Future enhancements could include:

1.  **Real API Integrations:**
    - Replace simulations with actual APIs for NSDL (PAN), CIBIL (Credit Score), and Bank Account Verification.
2.  **Video KYC (V-KYC):**
    - Implement WebRTC for live video verification with agents.
3.  **AI-Driven Fraud Detection:**
    - Machine learning models to detect document forgery or manipulate bank statements.
4.  **Customer Portal:**
    - A separate frontend for customers to track their application status and download certificates.
5.  **Rule Engine Configurator:**
    - A No-Code UI for Admins to modify BRE logic (e.g., change max FOIR from 60% to 65%) without deploying code.
6.  **WhatsApp Integration:**
    - Automated status updates sent to customers via WhatsApp Business API.

---

## 📂 Project Structure

```
root/
├── src/
│   ├── app/                 # Next.js App Router Pages & API
│   │   ├── api/             # Backend API Routes (Leads, Auth, Search)
│   │   ├── dashboard/       # Dashboard Page
│   │   ├── leads/           # Lead Management Pages
│   │   └── ...
│   ├── components/          # Reusable UI Components
│   │   ├── LeadForm.jsx     # Main complex form logic
│   │   ├── CamSheet.jsx     # CAM Generator
│   │   ├── Sidebar.jsx      # Navigation
│   │   └── ...
│   ├── context/             # Global State (Auth, Theme, Toast)
│   ├── lib/                 # Business Logic & DB Connectors
│   │   ├── logic.js         # BRE, EMI, Dedupe Functions
│   │   ├── mongodb.js       # DB Connection
│   └── models/              # Mongoose Schemas (User, Lead)
├── public/                  # Static Assets
└── ...
```

---

**License**
This project is created for educational and demonstration purposes.
