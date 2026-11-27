# LMS – Learning Management System

A full-stack Learning Management System (MERN). It lets students buy and watch courses, instructors create and manage courses, and admins manage the whole platform. It also includes realtime support tickets, payments, certificates, and analytics.

**Live demo:** [lms-mern-stack-three.vercel.app](https://lms-mern-stack-three.vercel.app)

---

## What this project does

- Students browse courses, enroll, watch lessons, and download certificates.
- Instructors create courses and see their students, orders, and analytics.
- Admins manage users, courses, organizations, site content, and support tickets.
- Users and admins can chat in realtime inside a support ticket.
- Payments are handled with Stripe; videos are streamed with VdoCipher.
- Notifications, email, and charts are included.

---

## Tech stack

**Frontend (`client/`)**
- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS 4, shadcn/ui, Radix UI
- TanStack Query, Redux Toolkit, React Hook Form + Zod
- Socket.io Client (realtime chat)
- Stripe.js (checkout), Recharts (charts), jspdf + html2canvas (certificates)
- NextAuth (Google / GitHub login), next-themes

**Backend (`server/`)**
- Node.js, Express 5, TypeScript
- MongoDB + Mongoose
- Socket.io (realtime tickets), Redis (caching)
- Cloudinary (images/files), Multer (uploads)
- Stripe (payments), VdoCipher (video), Nodemailer (email)
- JWT authentication and role-based access

---

## Project structure

```text
.
├── client/                 # Frontend (Next.js, port 3000)
│   ├── app/                # Pages and layouts
│   ├── components/         # UI components by feature
│   ├── hooks/              # React hooks
│   ├── lib/                # API clients and helpers
│   ├── redux/              # Redux store
│   └── types/              # TypeScript types
├── server/                 # Backend (Express, port 8000)
│   └── src/
│       ├── controllers/    # Request handlers
│       ├── services/       # Business logic
│       ├── repositories/   # Database access
│       ├── models/         # MongoDB models
│       ├── routes/         # API routes
│       ├── middlewares/    # Auth, validation, errors
│       ├── socket/         # Realtime ticket chat
│       └── scripts/        # Seed and database tools
└── README.md
```

---

## Pages by role

There are three user roles: **user** (student), **instructor**, and **admin**. The pages are grouped so each role has its own area. In the URLs below, `{id}` means a specific item (course, user, ticket, etc.).

| Area / role | Main pages | What they can do |
| --- | --- | --- |
| **Public** (any visitor) | `/`, `/courses`, `/course/{id}`, `/about`, `/faq`, `/policy` | See the landing page, browse and open courses, read FAQ and policies. |
| **Login / signup** | `/login`, `/signup`, `/forgot-password`, `/reset-password`, `/verification` | Create an account, log in, verify email, reset password. |
| **Student (`user`)** | `/user/profile`, `/user/access-course/{id}`, `/user/certificate/{courseId}/{certificateId}` | Edit profile, watch purchased courses, download certificates. |
| **Support (student)** | `/user/support`, `/support/create-ticket`, `/support/tickets/{ticketId}` | Open a support ticket and chat with an admin in realtime. |
| **Instructor** | `/instructor`, `/instructor/create-course`, `/instructor/analytics/courses`, `/instructor/analytics/orders`, `/instructor/notifications` | Dashboard, create courses, see course and order analytics, read notifications. |
| **Instructor (organization)** | `/instructor/organization-courses`, `/instructor/organization-students`, `/instructor/organization-orders`, `/instructor/organization-certificates` | Manage organization courses, students, orders, and certificates. |
| **Admin** | `/admin`, `/admin/users`, `/admin/courses`, `/admin/instructor-applications`, `/admin/analytics/*`, `/admin/invoices`, `/admin/certifications` | Manage users, courses, instructor requests, analytics, invoices, certificates. |
| **Admin (organization & content)** | `/admin/organizations`, `/admin/customization/*`, `/admin/team`, `/admin/account/*` | Manage organizations, edit hero/FAQ/categories/layout, manage team and account. |
| **Admin (support)** | `/admin/support/tickets`, `/admin/support/tickets/{ticketId}`, `/admin/account/tickets` | View the ticket queue, reply to tickets, and see assigned tickets. |
| **Organization signup** | `/organization/register`, `/organization/application` | Register an organization and apply as an organization. |

---

## How to run it

You need **Node.js 20+**, **MongoDB**, and **Redis** (local or cloud). For all features you also need keys for Cloudinary, Stripe, VdoCipher, and an SMTP email account.

### 1. Clone the project

```bash
git clone https://github.com/heshaam-alsayed/LMS-Mern-Stack.git
cd LMS-Mern-Stack
```

### 2. Start the backend

```bash
cd server
npm install
copy .env.example .env      # Mac/Linux: cp .env.example .env
# fill in your values in .env
npm run dev                 # API runs on http://localhost:8000
```

### 3. Start the frontend

Open a new terminal:

```bash
cd client
npm install
copy .env.example .env      # Mac/Linux: cp .env.example .env
# fill in your values in .env
npm run dev                 # website runs on http://localhost:3000
```

Open **http://localhost:3000** in your browser.

### Environment files

Each `.env.example` file shows what you need to fill in:

- **server/.env** — MongoDB URL, Redis URL, JWT secrets, Cloudinary, Stripe, VdoCipher, SMTP email.
- **client/.env** — API URL (`NEXT_PUBLIC_SERVER_URI`), Socket.io URL, NextAuth secret, optional Google/GitHub login keys.

> Keep real secret values out of Git — do not commit your `.env` files.

### Other commands

```bash
# Backend
npm run build && npm run start     # production
npm run seed:demo                  # add demo accounts
npm run seed:catalog               # add sample courses

# Frontend
npm run build && npm run start     # production
npm run lint                       # check code
```

---

## Links

- **Repository:** [github.com/heshaam-alsayed/LMS-Mern-Stack](https://github.com/heshaam-alsayed/LMS-Mern-Stack)
- **Live demo:** [lms-mern-stack-three.vercel.app](https://lms-mern-stack-three.vercel.app)
