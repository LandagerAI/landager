<h1 align="center">Landager</h1>
<p align="center">Modern Property Management for Landlords & Property Managers</p>
<p align="center">
<a href="https://landager.com">Website</a> · <a href="https://landager.com/docs">Documentation</a>
</p>

---

## What is Landager?

Landager is a full-stack, multilingual property management platform that helps landlords and property managers handle every part of rental property operations from a single dashboard. Track rent, manage tenants, handle maintenance, generate compliance documents, and more. Available in 33 languages.

Free plan available. 6-month free trial on Pro.

---

## Features

### Property & Unit Management
- Support for single family, multi-unit, apartment, land, and commercial properties
- Add and organize individual units within properties
- Track occupancy status per unit
- Attach photos and property-level details

### Tenant Management
- Full tenant profiles with contact info and emergency contacts
- Move-in and move-out date tracking
- Tenant status tracking (active, inactive, past)
- Link tenants to specific units and leases

### Lease Management
- Create and track leases with start/end dates
- Upload lease documents directly to the platform
- Configurable late fee rules per lease
- Custom rent due dates
- Automatic lease expiry notifications

### Rent Collection & Payment Tracking
- Record rent payments with multiple methods: cash, check, bank transfer, online
- Auto payment status tracking: pending, paid, late, partial, waived
- Rent collection progress visible on the dashboard
- Payment history per tenant

### Maintenance Request System
- Tenants and managers can submit maintenance requests
- Priority levels (low, medium, high, urgent)
- Photo uploads for issue documentation
- Cost tracking per request
- Vendor assignment to specific jobs
- Status tracking from open to resolved

### Expense Tracking
- Log expenses linked to properties, units, or maintenance requests
- Categorize expenses for reporting
- Track spending over time

### Vendor Directory
- Maintain a directory of contractors and service providers
- Assign vendors to maintenance jobs
- Store contact details and service categories

### Document Management
- Upload and organize property-related documents
- Status tracking per document: draft, sent, signed, expired
- Lease documents, inspection reports, notices all in one place

### Legal Compliance Document Generation
- Auto-generate compliance documents by country and state
- Stay aligned with local rental regulations
- Covers notices, disclosures, and legal templates

### Automated Reminders
- Rent due reminders
- Lease expiry alerts
- Maintenance follow-ups
- Inspection scheduling reminders
- Delivery via email, SMS, and push notifications

### Dashboard & Analytics
- Occupancy rate overview
- Rent collection progress
- Open maintenance request count
- Key metrics at a glance

### Reporting & Exports
- One-click PDF and Excel report exports
- Property-level and portfolio-level reports

### Vacancy Listings
- Create vacancy listings with photos
- Include amenities, pet policy, and unit details
- Share listings to attract tenants

### Built-in Support System
- Integrated support ticket system
- Track and respond to user issues within the platform

### Audit Trail & Activity Logs
- Full activity log for every action taken
- Track who did what and when

### Onboarding
- Guided onboarding flow for new users
- Interactive dashboard tour

### Documentation
- 27-section documentation covering every feature
- Available in 33 languages

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 |
| UI | React 19, Tailwind CSS 4 |
| Language | TypeScript |
| Database | PostgreSQL with Drizzle ORM |
| Auth | Auth.js v5 (Google OAuth + Credentials) |
| i18n | next-intl (33 locales) |
| Animations | GSAP |
| File Storage | AWS S3 / Cloudflare R2 |
| Billing | Lemon Squeezy |
| Validation | Zod |
| Docs | MDX |
| AI | Google GenAI SDK |

---

## Supported Languages

English, Arabic, Bulgarian, Chinese, Croatian, Czech, Danish, Dutch, Finnish, French, German, Greek, Hebrew, Hungarian, Indonesian, Italian, Japanese, Korean, Lithuanian, Norwegian, Persian, Polish, Portuguese, Romanian, Russian, Serbian, Slovak, Spanish, Swedish, Thai, Turkish, Ukrainian, Vietnamese

---

## Getting Started

```bash
git clone https://github.com/your-org/landager.git
cd landager
npm install
npm run dev
```

Visit `http://localhost:3000` to see the app.

---

## Deployment

Landager can be deployed on Vercel or self-hosted on your own server.

---

## License

See [LICENSE](./LICENSE) for details.
