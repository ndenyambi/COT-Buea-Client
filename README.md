# COT Buea — Student Portal (Client)

The student-facing web portal for the **College of Technology, University of Buea (COT Buea)**. Students use it to register for courses each semester, track fee payments, view CA scores and final results, and manage their account. Admin staff use a separate panel in the same app to manage faculties, upload course lists, and handle other back-office tasks.

This is one part of a three-repo suite built for COT Buea:

- **[COT-Buea-Client](https://github.com/ndenyambi/COT-Buea-Client)** (this repo) — the student/admin-facing React frontend
- **[COT-Buea-Server](https://github.com/ndenyambi/COT-Buea-Server)** — the PHP API backing this client
- **[COT-Buea-Admin](https://github.com/ndenyambi/COT-Buea-Admin)** — a separate admin dashboard
- **[COT-website](https://github.com/ndenyambi/COT-website)** — the public-facing department website (Laravel)

## Tech stack

- **React 17** (Create React App) with React Router v5
- **Material UI** (`@mui/material` and the older `@material-ui/core`, mixed — a sign of the app growing over time)
- **Axios** for API calls to the COT-Buea-Server backend
- **SweetAlert** for user-facing alerts/confirmations
- **xlsx** for exporting data (e.g. transactions, results) to Excel

## Architecture

```mermaid
flowchart LR
    subgraph Browser
        A[React App<br/>COT-Buea-Client]
    end
    subgraph Backend
        B[COT-Buea-Server<br/>PHP API]
        D[(MySQL)]
    end
    A -- "axios (REST)" --> B
    B --> D
    A -. "admin tasks" .-> E[COT-Buea-Admin]
```

The client talks to the COT-Buea-Server API over REST (via `axios`) for everything: registration, course data, results, and payments. It does not hold its own data store.

## Key features

**Student side**
- Multi-step registration flow (`Registration/PageOne` → `PageFour`, then a confirmation page)
- Course registration per semester (`CourseRegistration.jsx`)
- CA scores and final results (`CA.jsx`, `FinalResult.jsx`, `FinalRegisteredCourses.jsx`)
- Fee payment and transaction history, exportable to Excel (`PayFee.jsx`, `Transactions.jsx`, `Excel.jsx`)
- Profile management — change photo, change password, view info (`ChangePhoto.jsx`, `Info.jsx`, `changePassword/`)
- Login, logout, and route protection (`Login.jsx`, `Logout.jsx`, `ProtectedRoutes.jsx`)

**Admin side**
- Faculty management, course upload, admin password reset (`Admin/Faculty.jsx`, `Admin/UploadCourses.jsx`, `Admin/Password.jsx`)

## Local setup

```bash
git clone https://github.com/ndenyambi/COT-Buea-Client.git
cd COT-Buea-Client
npm install
npm start
```

The app runs at `http://localhost:3000` and expects a COT-Buea-Server instance to be reachable (see that repo for setup). Update the API base URL used by `axios` calls throughout `src/components/` to point at wherever your server instance is running.

## Environment variables

This CRA app doesn't currently centralize its API URL in a `.env` file — it's hardcoded per-component. If you deploy this, the recommended change is to introduce a single `REACT_APP_API_BASE_URL` variable and reference it everywhere instead of hardcoded URLs. Example `.env`:

```
REACT_APP_API_BASE_URL=https://your-cot-buea-server.example.com/api
```

## Deployment

This is a static, frontend-only React build — it can be deployed for free on **Vercel** or **Netlify** as long as a COT-Buea-Server instance (or a mock API) is reachable from the deployed URL.

**Vercel:**
1. Import the repo at [vercel.com/new](https://vercel.com/new)
2. Framework preset: Create React App (auto-detected)
3. Build command: `npm run build`, output directory: `build`
4. Add any environment variables (e.g. `REACT_APP_API_BASE_URL`) under Project Settings → Environment Variables
5. Deploy — Vercel will serve it on a free `*.vercel.app` domain

**Netlify** works the same way: `npm run build`, publish directory `build`, with env vars set in Site Settings → Environment Variables.

Note the backend (COT-Buea-Server) needs its own hosting with a MySQL database — this client alone won't be functional without it.

---

Developed by [Nfor Nde Nyambi](https://nde.ndetek.com)
