# Roadside AAA

Roadside vehicle assistance, mechanic booking and job coordination platform.

## Features

- Customer and mechanic accounts with password hashing and JWT sessions
- Vehicle profiles and roadside service requests
- Verified mechanic directory and approximate distance sorting
- Mechanic job acceptance and status updates
- Opt-in mechanic location sharing and customer tracking
- Request timeline, service history and invoice records
- Customer complaints and administrator resolution
- Administrator mechanic verification, operational KPIs and reports
- Responsive website served from the `public` folder

## Deployment architecture

- **Website:** Netlify static hosting
- **API:** Netlify Functions (Express wrapped with `serverless-http`)
- **Database:** Neon PostgreSQL (use the pooled connection string)
- **Source code:** GitHub

The browser calls the API using same-origin `/api/*` routes. Netlify rewrites those routes to `netlify/functions/api.js`.

## Deploy to Netlify

1. Push or merge this project into the GitHub branch you want Netlify to deploy.
2. In Netlify, choose **Add new site → Import an existing project** and connect GitHub.
3. Select the `Roadside-AAA` repository and the deployment branch.
4. Use these build settings:
   - Build command: `npm install`
   - Publish directory: `public`
   - Functions directory: `netlify/functions`
5. Create a PostgreSQL database in Neon. Copy its **pooled** connection string.
6. In Netlify, open **Site configuration → Environment variables** and add:

   | Variable | Value |
   | --- | --- |
   | `DATABASE_URL` | Neon pooled PostgreSQL connection string |
   | `JWT_SECRET` | A long, randomly generated secret |
   | `ADMIN_EMAIL` | The email address for the platform administrator |
   | `ADMIN_SETUP_KEY` | A separate long, private key used only when creating the administrator account |
   | `NODE_ENV` | `production` |

7. Trigger a new deploy after saving the variables.
8. Register the administrator using the exact `ADMIN_EMAIL` and enter the `ADMIN_SETUP_KEY` in the registration form. Keep this key private. Customer and mechanic accounts should leave that field blank.
9. Test `https://YOUR-SITE.netlify.app/api/health`. A successful response reports `ok: true` and `PostgreSQL connected`.

**Important:** Never put real database URLs, JWT secrets, or the admin setup key in GitHub. Set them only in Netlify's environment-variable settings. If you change environment variables, trigger a fresh deploy so the functions receive them.

## Local development

1. Install Node.js 24.
2. Run `npm install`.
3. Copy `.env.example` to `.env`.
4. Set `DATABASE_URL`, `JWT_SECRET`, `ADMIN_EMAIL`, and `ADMIN_SETUP_KEY` in `.env`.
5. Run `npm start` and open `http://localhost:3000`.

## Operational notes

- Netlify Functions are serverless; use the Neon pooled connection string to manage database connections.
- Browser location permission is required. Mechanic location sharing works while the partner page is open and permission is granted; it is not background tracking.
- Distances are straight-line estimates, not road-route distances or guaranteed arrival times.
- Invoices are service records; online payment processing is not included.
- This is not an emergency dispatch service. For immediate danger, contact local emergency services.
