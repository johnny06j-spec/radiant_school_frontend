# Radiant School Management System (Frontend)

A full-stack web platform for managing school operations: student records, enrolment, academic workflows and school-fee payments. Currently serves 345 registered students across multiple campuses.

**Live portal:** http://portal.radiantintellectualscollege.com/

The school's public website is a separate project: https://www.radiantintellectualscollege.com/

## Features

- JWT authentication with role-based access (Admin, Teacher, Student)
- Student records, enrolment and academic workflows
- School-fee payments with Paystack, including server-side webhook verification, payment tracking and fee summaries
- Student passport-photo upload with Cloudinary
- Multi-campus support with an admin campus switcher
- Parent accounts that can link and switch between several children
- Receipt ledger with downloadable school-branded receipts, and an admin tool to verify payments by receipt number or transaction reference
- Light and dark mode, mobile-friendly layout

## Tech Stack

| Layer | Tools |
| --- | --- |
| Frontend | React, JavaScript, HTML, CSS |
| Backend | Node.js, Express.js, REST API |
| Database | MongoDB |
| Services | Paystack, Cloudinary |
| Deployment | Vercel (frontend), Render (backend) |

## Screenshots

**Admin dashboard and student portal**

![Admin dashboard](screenshots/admin-dashboard.png) ![Student portal](screenshots/student-portal.png)

**Fee breakdown and Paystack payment**

![Fee breakdown](screenshots/fee-breakdown.png) ![Payment summary](screenshots/payment-summary.png)

**Admin payment verification**

![Payment verification](screenshots/payment-verification.png)

## Getting Started

### Prerequisites

- Node.js 18 or later
- The backend API running or deployed: https://github.com/johnny06j-spec/radiant_school_backend

### Installation

```bash
git clone https://github.com/johnny06j-spec/radiant_school_frontend.git
cd radiant_school_frontend
npm install
```

### Environment variables

Create a `.env` file in the project root with the address of the backend API. Use the exact variable name your code reads (it must start with `VITE_`).

```
VITE_API_URL=https://your-backend-url/api
```

### Run the app

```bash
npm run dev
```

## Related Repositories

- Frontend: https://github.com/johnny06j-spec/radiant_school_frontend
- Backend: https://github.com/johnny06j-spec/radiant_school_backend

## Author

Johnny | johnny06j@gmail.com | https://github.com/johnny06j-spec
