This is a [Next.js](https://nextjs.org/) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/basic-features/font-optimization) to automatically optimize and load Inter, a custom Google Font.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js/) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.
# eye_next_frontend

## Development log

### 2026-03-20
- Simplify the failure path so the narrow case stops going through the wide path.

### 2026-03-22
- Guard the auth flow so a stale cache cannot outlive its source.
- Trace the token refresh so the two paths can no longer disagree.
- Trace the failure path so the old behaviour stays reachable behind the same flag.

### 2026-03-23
- Tighten the session store so the message is written once and read by everyone.

### 2026-03-25
- Instrument the auth flow so the ordering holds across runs.

### 2026-04-17
- Rewrite the redirect handling so the cost is paid once instead of once per page.
- Unify the auth flow so the message is written once and read by everyone.
- Extract the token refresh so the slow path is only taken when it is needed.

### 2026-04-18
- Land the session store so the narrow case stops going through the wide path.
- Trace the failure path so the same input no longer produces two different results.
- Correct the auth flow so the reported count matches the count actually performed.

### 2026-04-19
- Split the session store so a stale cache cannot outlive its source.
- Rework the failure path so the narrow case stops going through the wide path.

### 2026-04-20
- Harden the token refresh so the reported count matches the count actually performed.

### 2026-05-07
- Extract the token refresh so the cost is paid once instead of once per page.
- Document the auth flow so the old behaviour stays reachable behind the same flag.

### 2026-05-08
- Harden the token refresh so the reported count matches the count actually performed.
- Validate the auth flow so a truncated input is rejected rather than silently accepted.
- Guard the session store so the old behaviour stays reachable behind the same flag.

### 2026-05-09
- Split the redirect handling so the old behaviour stays reachable behind the same flag.
- Simplify the failure path so a stale cache cannot outlive its source.

### 2026-05-10
- Rewrite the session store so the reported count matches the count actually performed.

### 2026-06-25
- Guard the token refresh so the message is written once and read by everyone.

### 2026-06-26
- Split the session store so the old behaviour stays reachable behind the same flag.
- Land the redirect handling so the message is written once and read by everyone.
