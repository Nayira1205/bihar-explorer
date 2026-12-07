# Bihar Explorer

**Live demo: [bihar-explorer.vercel.app](https://bihar-explorer.vercel.app/)**

A travel guide website for Bihar. I built it as my final year project because Bihar has a lot of history, food and festivals, but it's hard to find all of it in one place. The site lets you browse destinations, read about local food and festivals, explore by district and get a rough trip plan based on what you like.

It's a full-stack MERN project: a React frontend and an Express + MongoDB backend.

## What it does

- **Destinations**: list with search and filters (category, district), and a detail page for each place with entry fee, timings, best season, nearby places and tips
- **Food and festivals**: famous Bihari dishes (litti chokha, champaran mutton, thekua, khaja...) and festivals like Chhath, Sama-Chakeva and Sonepur Mela
- **Explore by district**: pick a district and see what's there
- **Travel companion and planner**: answer a few questions (who is travelling, budget, season, interests) and get a day-wise plan with an estimated cost
- **Login and register**: JWT stored in an httpOnly cookie
- **Admin**: admin users can add, edit and delete destinations, foods and festivals
- **Wishlist, contact form, newsletter signup, gallery and blog pages**

## Tech stack

| Part | Tools |
|---|---|
| Frontend | React 19, Vite, React Router, Tailwind CSS 4, Framer Motion, Axios |
| Backend | Node.js 22, Express, Mongoose |
| Database | MongoDB (Atlas) |
| Auth | JWT in httpOnly cookie, bcryptjs for password hashing |

## Folder structure

```
bihar-explorer/
├── client/        # React app
│   └── src/
│       ├── components/   # layout, sections, ui, common
│       ├── pages/        # one file per route
│       ├── context/      # auth and wishlist state
│       ├── data/         # content stores and planner logic
│       ├── hooks/
│       ├── lib/api.js    # API calls
│       └── utils/        # image name -> file mapping
└── server/        # Express API
    ├── config/       # db connection
    ├── controllers/
    ├── middleware/   # auth, error handling
    ├── models/       # Mongoose schemas
    ├── routes/
    └── seed/         # starter data + seed script
```

## How to run it

You need Node 22 and a MongoDB database (Atlas free tier works, or a local MongoDB).

**1. Clone**

```bash
git clone https://github.com/Nayira1205/bihar-explorer.git
cd bihar-explorer
```

**2. Backend**

```bash
cd server
npm install
cp .env.example .env
```

Open `.env` and fill in `MONGODB_URI` and `JWT_SECRET` (the other values have working defaults). Then:

```bash
npm run seed    # adds the starter destinations, foods, festivals and an admin account
npm run dev     # runs on http://localhost:5000
```

**3. Frontend** (new terminal)

```bash
cd client
npm install
npm run dev     # runs on http://localhost:5173
```

If your backend is not on `http://localhost:5000`, create `client/.env` with `VITE_API_URL=<your api url>/api`.

## Environment variables (server)

| Name | What it's for |
|---|---|
| `MONGODB_URI` | MongoDB connection string |
| `PORT` | API port (default 5000) |
| `CLIENT_URL` | Frontend URL allowed by CORS (default `http://localhost:5173`) |
| `JWT_SECRET` | Secret for signing tokens |
| `JWT_EXPIRES_IN` | Token expiry (default 7d) |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Admin account created by the seed script |

Change the admin email and password if you ever deploy this. The defaults are visible in the repo.

## API

Base URL is `http://localhost:5000/api`.

| Route | Method | Access |
|---|---|---|
| `/auth/register`, `/auth/login`, `/auth/logout` | POST | public |
| `/auth/me` | GET | logged in |
| `/destinations`, `/destinations/:slug` | GET | public |
| `/foods`, `/foods/:slug` | GET | public |
| `/festivals`, `/festivals/:slug` | GET | public |
| `/destinations`, `/foods`, `/festivals` (POST, PUT, DELETE) | | admin only |
| `/contact` | POST (public), GET (admin) | |
| `/newsletter` | POST (public), GET (admin) | |

The first user to register becomes admin. Every user after that is a normal user. `server/README.md` has more detail about each route.

## Deployment

The frontend is deployed on Vercel at [bihar-explorer.vercel.app](https://bihar-explorer.vercel.app/). For a deployed setup:

- Set `VITE_API_URL` in the Vercel project settings to the URL of the hosted backend (ending in `/api`)
- Set `CLIENT_URL` on the backend to `https://bihar-explorer.vercel.app` so CORS and the login cookie work
- Set `NODE_ENV=production` on the backend and use a strong `JWT_SECRET` and a new admin password

## Things I ran into

- **MongoDB Atlas SSL error**: I kept getting an "SSL alert number 80" error when connecting from newer Node versions. Forcing TLS 1.2 in `server/config/db.js` fixed it.
- **Cookies and CORS**: for the login cookie to work, the server needs `credentials: true` and the client needs `credentials: "include"`, and `CLIENT_URL` has to match the frontend origin exactly.
- **Images**: the database only stores image file names, and the frontend maps those names to the files in `client/src/assets/images`.

## What's not done yet

- Wishlist is saved in the browser (`localStorage`) only. The API calls are written in `client/src/lib/api.js` but the backend routes are not there yet.
- Blogs, gallery and FAQ are static data in the frontend, not coming from the database.
- No password reset or email verification.
- No rate limiting on login, and input validation is basic.
- No tests yet.

## Future plans

- Save wishlist and travel plans per user in the database
- Reviews and ratings for destinations
- AI features: a chatbot that answers questions about Bihar, and a smarter itinerary generator
- Interactive map and live weather on destination pages

## Author

Nayira, final year B.Tech student. Feel free to open an issue if you find a bug or have a suggestion.
