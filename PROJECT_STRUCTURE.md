# KLAS - Multi-Tenant School Management SaaS
## Project Folder Structure

```
klas-saas/
├── .env.local.example          # Environment variables template
├── .env.local                  # Local environment (gitignored)
├── .eslintrc.json              # ESLint configuration
├── .gitignore                  # Git ignore rules
├── next.config.ts              # Next.js configuration
├── tailwind.config.ts          # Tailwind CSS configuration
├── tsconfig.json               # TypeScript configuration
├── package.json
├── package-lock.json
├── jest.config.js              # Testing configuration
├── README.md
│
├── public/                     # Static assets
│   ├── images/
│   ├── icons/
│   └── logos/
│
├── src/
│   ├── app/                    # Next.js 15 App Router
│   │   ├── layout.tsx          # Root layout
│   │   ├── page.tsx            # Home page
│   │   ├── globals.css         # Global styles
│   │   ├── (auth)/             # Auth routes group
│   │   │   ├── layout.tsx
│   │   │   ├── login/page.tsx
│   │   │   ├── signup/page.tsx
│   │   │   ├── forgot-password/page.tsx
│   │   │   └── reset-password/[token]/page.tsx
│   │   │
│   │   ├── (dashboard)/        # Protected dashboard routes
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx
│   │   │   ├── settings/
│   │   │   ├── students/
│   │   │   ├── teachers/
│   │   │   ├── parents/
│   │   │   ├── classes/
│   │   │   ├── subjects/
│   │   │   ├── attendance/
│   │   │   └── admin/
│   │   │
│   │   ├── api/                # API routes
│   │   │   ├── auth/
│   │   │   ├── students/
│   │   │   ├── teachers/
│   │   │   ├── parents/
│   │   │   ├── classes/
│   │   │   ├── subjects/
│   │   │   ├── attendance/
│   │   │   └── tenants/
│   │   │
│   │   └── error.tsx
│   │
│   ├── components/             # React components
│   │   ├── ui/                 # ShadCN/UI components
│   │   ├── layout/
│   │   ├── auth/
│   │   ├── common/
│   │   ├── students/
│   │   ├── teachers/
│   │   ├── parents/
│   │   ├── classes/
│   │   ├── subjects/
│   │   └── attendance/
│   │
│   ├── lib/                    # Utilities
│   │   ├── auth.ts
│   │   ├── api-client.ts
│   │   ├── permissions.ts
│   │   ├── validators.ts
│   │   ├── supabase.ts
│   │   └── constants.ts
│   │
│   ├── hooks/                  # Custom hooks
│   │   ├── useAuth.ts
│   │   ├── useUser.ts
│   │   ├── useFetch.ts
│   │   └── useTenant.ts
│   │
│   ├── types/                  # TypeScript types
│   │   ├── auth.ts
│   │   ├── user.ts
│   │   ├── student.ts
│   │   ├── teacher.ts
│   │   ├── parent.ts
│   │   ├── class.ts
│   │   ├── subject.ts
│   │   └── attendance.ts
│   │
│   ├── schemas/                # Zod validation
│   │   ├── auth.ts
│   │   ├── student.ts
│   │   └── ...
│   │
│   ├── services/               # Business logic
│   │   ├── auth.service.ts
│   │   ├── student.service.ts
│   │   └── ...
│   │
│   ├── middleware/
│   │   ├── auth.middleware.ts
│   │   └── tenant.middleware.ts
│   │
│   └── styles/
│
├── database/                   # Database
│   ├── migrations/
│   ├── seeds/
│   └── schema.sql
│
├── tests/
├── docs/
└── scripts/
```