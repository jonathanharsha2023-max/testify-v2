# Testify v2 — Python backend, real accounts, real uploads, real globe pins

This is a big step up from the v1 prototype: it's a real client-server app.

| | v1 | v2 (this version) |
|---|---|---|
| Data | mock data, browser localStorage | **Python (Flask) + SQL database** |
| Sign-up | none | **"Sign up with Google"** (real OAuth) |
| Posting | text only, never saved server-side | **text + photo/video, saved permanently** |
| Globe | stylized wireframe, mock coordinates | **textured Earth, pinned at each user's real location** |

### An honest note on scope
You asked for "Facebook/Instagram-level" code. That's not something any
single build can hand you — those apps represent thousands of engineers
and years of infrastructure (global CDNs, mobile apps, ML-based moderation,
recommendation engines, etc.). What you have here is a **real, working
two-tier app** — legitimate auth, a real database, real file storage, a real
3D globe — that is architected so each of those bigger pieces can be added
later without a rewrite. Treat this as your v2 foundation, not the finish line.

---

## How it works

1. **Backend** (`/backend`) — Flask API. Verifies Google sign-ins, stores
   users/testimonies/follows/amens in a database (SQLite by default, swap
   in Postgres for production), and stores uploaded photos/videos on disk.
2. **Frontend** (`/frontend`) — the same React + Three.js app as v1, now
   talking to the real backend instead of mock data.

## Setup

### 1. Get a Google OAuth Client ID (for "Sign up with Google")

1. Go to [Google Cloud Console → Credentials](https://console.cloud.google.com/apis/credentials).
2. Create an OAuth 2.0 Client ID → Application type: **Web application**.
3. Under **Authorized JavaScript origins**, add `http://localhost:5173`
   (and later your real domain).
4. Copy the Client ID — you'll paste it into both `.env` files below.

### 2. Backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # then edit .env and paste your GOOGLE_CLIENT_ID
python app.py
```

Runs on `http://localhost:5000`. A `testify.db` SQLite file and an
`uploads/` folder are created automatically on first run.

### 3. Frontend

```bash
cd frontend
npm install
cp .env.example .env            # paste the same GOOGLE_CLIENT_ID here too
npm run dev
```

Open the printed URL (usually `http://localhost:5173`). Click **Sign in
with Google** in the top right, allow location access when prompted (so
your testimony gets pinned), then share a testimony from the feed.

---

## What's real vs. what's still a placeholder

**Real and working:**
- Google sign-in verified server-side (no fake tokens)
- Testimonies, users, follows, and amens persisted in a real database
- Photo/video upload saved to disk and served back to the feed
- Each testimony pinned at the poster's actual browser-reported location
- Follow / Amen / Share / tag-filter all hitting real API endpoints

**Deliberately simplified for v1.0 of this backend** (see Roadmap):
- Globe continents are procedurally drawn, not a real satellite texture
  (zero external image dependencies) — see "Upgrading the globe texture" below
- Location is captured once via the browser; there's no map picker to
  manually set/correct it yet
- No content moderation queue
- No password-based login — Google only, by design, since that's what you asked for
- SQLite, not a production-grade database — fine for hundreds of users, not millions

## Upgrading the globe texture

`frontend/src/components/Globe.jsx` currently draws the Earth's continents
procedurally on a canvas. To use a real satellite image instead:

1. Drop an equirectangular Earth image (e.g. NASA's public-domain "Blue
   Marble") into `frontend/public/earth.jpg`.
2. In `Globe.jsx`, replace the `generateEarthTexture()` call with:
   ```js
   const earthTexture = new THREE.TextureLoader().load('/earth.jpg')
   ```
3. If continents look rotated relative to your pins, adjust
   `TEXTURE_ROTATION_OFFSET` at the top of the file.

## Roadmap: this prototype → a real public product

1. **Production database** — move from SQLite to Postgres (e.g. via
   Supabase or RDS); the SQLAlchemy models don't need to change.
2. **Object storage for media** — move uploads from local disk to S3 /
   Cloudflare R2, and put a CDN in front of them.
3. **Content moderation** — a report button, an admin review queue, and
   probably an automated image/video moderation API before any public launch.
   This is the single most important thing to add before real users arrive.
4. **Pagination** — `/api/posts` currently returns everything; add
   cursor-based pagination once you have more than a few hundred posts.
5. **Notifications** — email or push when someone follows you or "amens"
   your testimony.
6. **Mobile apps** — React Native or Flutter, reusing this same Flask API.
7. **Rate limiting & abuse prevention** — especially on `/api/posts` (post
   spam) and `/api/auth/google` (account creation abuse).
8. **Privacy controls** — let users choose city-level vs. exact location,
   or opt out of the globe entirely.

## Project structure

```
backend/
  app.py             Flask app factory, registers routes, serves /uploads
  config.py           env-driven settings
  models.py            User, Post, Follow, Amen (SQLAlchemy)
  auth_utils.py         Google token verification + app session JWTs
  routes/
    auth.py             POST /api/auth/google, GET /api/auth/me
    users.py            profile edit (incl. lat/lng), follow/unfollow
    posts.py             feed list/create (with media upload), amen, share
  uploads/              user-submitted photos/videos land here
  requirements.txt
  .env.example

frontend/
  src/
    api/client.js        fetch wrapper for the backend
    context/AppContext.jsx  app state, now backed by real API calls
    components/
      Globe.jsx            textured 3D Earth, pins from real coordinates
      Hero.jsx             homepage wrapper around the globe
      GoogleSignIn.jsx      "Sign in with Google" button
      Navbar.jsx, Feed.jsx, PostCard.jsx, CreatePostModal.jsx,
      TagFilter.jsx, Profile.jsx
  .env.example
```
