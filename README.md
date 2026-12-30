# Sales tracker for an insurance office

A lead-tracking web app that a 15 to 20 person insurance office uses in place of spreadsheets. This repo is the frontend.

Each role signs in and sees only what it needs:

| Role | What they do |
|---|---|
| **Admin** | Creates users, assigns telecallers to executives, and sees every lead |
| **Telecaller** | Adds leads, updates them, and sees which executives they work with |
| **Executive** | Sees assigned leads and records how each meeting went |

## How it works

- React 19 with Vite and React Router, one dashboard per role
- Axios adds the signed-in user's JWT to every request
- The API runs separately on Node.js, Express and PostgreSQL

## Run it

```bash
npm install
npm run dev
```

The API address is set in `src/assets/utils/axiosInstance.js`. You need your own API and an account to sign in.

Built by [Parshva Patel](https://github.com/Parshvacancodeit) with contributions from [niikett](https://github.com/niikett).
