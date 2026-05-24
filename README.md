# Everlasting Rock of Ages Co-op Demo Platform

A web-based demo platform for **Everlasting Rock of Ages Multipurpose Cooperative Society Limited**.

This demo is designed to help founding members, executives, stakeholders, and development partners visualise how the Society can operate digitally using a member-focused cooperative fintech model.

The platform supports member onboarding, founding member attendance capture, contributions, thrift savings, share capital tracking, welfare support, loan requests, governance voting, reporting, and compliance controls.

---

## 1. Project Purpose

The purpose of this demo is to show how Everlasting Rock of Ages Multipurpose Cooperative Society Limited can use a web platform to:

- Register and manage members.
- Capture founding member attendance.
- Assign unique membership IDs.
- Track entrance fees, share capital, thrift savings, welfare contributions, and loan repayments.
- Support member loans and welfare requests.
- Provide member dashboards and statements.
- Support cooperative governance through notices, voting, resolutions, and reports.
- Provide executive/admin dashboards for approvals, reporting, and oversight.
- Demonstrate digital platform controls such as KYC, privacy, cybersecurity, audit trails, and reconciliation.

---

## 2. Brand Theme

The platform uses a blue-themed visual identity inspired by the Society's official logo.

### Primary Colours

- Deep Navy Blue
- Royal Blue
- Sky Blue
- White
- Soft Blue Backgrounds

### Brand Feel

The design direction is:

- Trustworthy
- Cooperative
- Professional
- Fintech-ready
- Member-focused
- Simple enough for non-technical members

---

## 3. Main Demo Features

### 3.1 Demo Home

The landing dashboard introduces the platform and gives users a guided demo flow.

It includes:

- Society logo and name
- Demo mode notice
- Summary statistics
- Contribution trend chart
- Recent platform activity
- Core platform modules

### 3.2 Member View

This shows what an ordinary or founding member would see after login.

Key features include:

- Member profile summary
- Membership ID
- Savings balance
- Share capital balance
- Loan eligibility
- Pending votes
- Quick actions for payment, loan request, voting, and records
- Member notifications

### 3.3 Executive/Admin View

This shows what cooperative executives and authorised administrators would use.

Key features include:

- Approval queue
- Pending member applications
- KYC review items
- Loan request review
- Payment confirmation
- Board pack generation
- Audit trail export

### 3.4 Founding Member Attendance Register

The demo includes an attendance register for founding members.

Current founding attendance list captured:

1. Nyadah Nicholas Hamman
2. Duyiro Soba Felix
3. Gideon Chidebere Edward
4. Ayuba Kwasako Danburam
5. Hauwa Bako Tolba
6. Samaila Bitrus
7. Anthony Yambamungude
8. Bome Joab Pangara
9. Rifkatu Simon Lamiya
10. Yural Jimmy
11. Sadiq Hickson
12. Lucky Yila Sarki
13. Tanko John Dogari
14. Tina Saraki Kainu
15. Benedict Barnabas Malle
16. Jonathan Timothy Adamu
17. Micah Musa
18. Ibro Bala
19. Frank Esrom Tahula

Each founding member is assigned a demo membership ID in the format:

```text
ERA/2026/001
ERA/2026/002
ERA/2026/003
```

### 3.5 Contributions Module

The contribution module demonstrates how the Society can track:

- Entrance fee
- Annual subscription
- Minimum shareholding
- Monthly thrift savings
- Special savings
- Welfare contribution
- Project contribution
- Loan repayments

### 3.6 Loans and Welfare Module

The demo shows a controlled workflow for:

- Loan applications
- Loan purpose capture
- Guarantor/surety review
- Credit committee review
- Repayment schedule
- Default monitoring
- Welfare support request
- Emergency member support

### 3.7 Governance Module

The governance section demonstrates:

- Member voting
- Resolutions
- Meeting notices
- Approved minutes
- One-member-one-vote principle
- AGM and committee records

### 3.8 Reports Module

The reporting module includes demo actions for:

- Member statements
- Monthly financial summary
- Loan portfolio report
- Welfare fund report
- Audit trail
- Board pack

### 3.9 Bye-Law Fit Section

This section shows how the platform aligns with the Society's bye-laws, including:

- Member onboarding
- Share capital
- Thrift savings
- Loans
- Welfare and social impact
- Digital platform operation
- Regulatory boundary
- Standing committees
- Data protection and cybersecurity controls

---

## 4. Technology Stack

This demo is built as a React web application.

Recommended stack:

```text
Frontend: React + Vite
Styling: Tailwind CSS utility classes
Icons: lucide-react
Charts: Recharts
Deployment: Vercel or Netlify
```

Required packages:

```bash
npm install lucide-react recharts
```

If Tailwind CSS is not already configured, it should be added before final development.

---

## 5. Local Setup Instructions

### 5.1 Install Node.js

Install the latest Long-Term Support version of Node.js.

Check installation:

```bash
node -v
npm -v
```

### 5.2 Create the React Project

```bash
npm create vite@latest everlasting-rock-coop-demo -- --template react
```

### 5.3 Enter the Project Folder

```bash
cd everlasting-rock-coop-demo
```

### 5.4 Install Dependencies

```bash
npm install
npm install lucide-react recharts
```

### 5.5 Add the Demo Code

Open the project in VS Code:

```bash
code .
```

Then open:

```text
src/App.jsx
```

Delete the existing content and paste the full demo code.

### 5.6 Run the Demo Locally

```bash
npm run dev
```

Open the local link shown in the terminal. It will usually look like:

```text
http://localhost:5173/
```

---

## 6. Deployment Instructions

### Recommended Deployment: Vercel

1. Push the project to GitHub.
2. Create a free Vercel account.
3. Click **New Project**.
4. Import the GitHub repository.
5. Click **Deploy**.
6. Copy the generated live link and share it with colleagues or founding members.

Example live link format:

```text
https://everlasting-rock-coop-demo.vercel.app
```

### Alternative Deployment Options

- Netlify
- StackBlitz
- CodeSandbox
- GitHub Pages

---

## 7. Suggested Demo Testing Flow

When sharing the demo with colleagues or founding members, ask them to test the following:

1. Open the demo home page.
2. Review the Society branding and logo.
3. Open the Member View.
4. Review the member dashboard.
5. Open the Founding Member Register.
6. Confirm names and membership ID format.
7. Review the Contributions module.
8. Review the Loans and Welfare module.
9. Review the Governance/Voting section.
10. Review the Reports section.
11. Review the Bye-Law Fit section.
12. Share feedback on missing features, unclear wording, and preferred improvements.

---

## 8. Suggested Feedback Questions

Use these questions when collecting feedback:

```text
1. Is the platform easy to understand?
2. Does the branding reflect Everlasting Rock of Ages properly?
3. Are the founding member names correctly captured?
4. Is the membership ID format acceptable?
5. Are there missing contribution categories?
6. Is the loan/welfare workflow clear?
7. Should members be able to download statements?
8. What reports should executives see first?
9. What features should be included in the first live MVP?
10. What features can wait until later?
```

---

## 9. Recommended MVP Scope

The first live version should focus on the following:

### Member Features

- Registration
- Login
- Profile update
- KYC document upload
- Nominee/beneficiary capture
- View savings balance
- View share capital balance
- View welfare contribution
- View payment history
- Download member statement
- Apply for loan
- Apply for welfare support
- Vote on resolutions
- Receive notices

### Admin Features

- Approve members
- Assign membership IDs
- Review KYC
- Confirm payments
- Manage contribution categories
- Review loan requests
- Review welfare requests
- Generate reports
- Manage voting/resolutions
- Export audit trail
- Manage roles and permissions

### Compliance Features

- Role-based access
- Audit logs
- Privacy notice
- Consent records
- Monthly reconciliation
- Backup and recovery
- Incident register
- Vendor/partner records

---

## 10. Important Compliance Note

This demo should not be presented as a licensed banking, payment, mobile money, insurance, investment, securities, or public lending platform.

The Society should remain cooperative-led and should use duly licensed banks, payment service providers, microfinance banks, insurance companies, investment firms, or other regulated partners where regulated services are required.

The platform should manage cooperative records, member engagement, savings ledgers, governance, welfare workflows, reports, and internal administration.

---

## 11. Suggested Folder Structure

A future production-ready project may use this structure:

```text
everlasting-rock-coop-demo/
├── public/
│   └── logo.png
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── Sidebar.jsx
│   │   ├── StatCard.jsx
│   │   └── ModuleCard.jsx
│   ├── data/
│   │   └── foundingMembers.js
│   ├── pages/
│   │   ├── Overview.jsx
│   │   ├── MemberView.jsx
│   │   ├── AdminView.jsx
│   │   ├── Members.jsx
│   │   ├── Contributions.jsx
│   │   ├── Loans.jsx
│   │   ├── Governance.jsx
│   │   ├── Reports.jsx
│   │   └── ByeLawFit.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── package.json
└── README.md
```

---

## 12. Development Roadmap

### Phase 1: Demo Review

- Validate branding
- Validate founding member list
- Validate platform sections
- Collect feedback from executives and founding members

### Phase 2: MVP Specification

- Prepare Software Requirement Specification
- Define database tables
- Define user roles
- Define payment workflow
- Define loan workflow
- Define reports
- Define compliance requirements

### Phase 3: MVP Build

- Authentication
- Member registration
- Admin approval
- Member ledger
- Contribution tracking
- Report export
- Basic governance voting

### Phase 4: Pilot Launch

- Onboard founding members
- Run first contribution cycle
- Generate statements
- Test loan/welfare request workflow
- Collect feedback

### Phase 5: Full Platform Expansion

- Payment integration
- KYC integration
- SMS/WhatsApp notification
- Advanced loan scoring
- Mobile app
- Partner services
- Marketplace
- Social impact dashboard

---

## 13. Demo Status

```text
Status: Demo-ready
Version: 0.1.0
Platform Type: Web-based React Demo
Target Users: Founding Members, Executives, Developers, Stakeholders
Theme: Blue cooperative fintech identity
```

---

## 14. Maintainer

```text
Everlasting Rock of Ages Multipurpose Cooperative Society Limited
Gombe State, Nigeria
```

---

## 15. Disclaimer

This is a demo platform for presentation, validation, and stakeholder alignment. It uses sample financial values and sample workflows. It is not yet a production financial system and should not be used for real member funds until proper development, testing, security review, legal review, regulatory review, and executive approval have been completed.
