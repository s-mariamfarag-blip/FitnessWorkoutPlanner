# Fitness & Workout Planner: React Frontend (Phase 3)

The static Phase 2 prototype (`/frontend`) migrated into a component-based
Single Page Application with **React 19, Vite, React Router, Tailwind CSS v4
(installed locally, no CDN) and Recharts**.

## Run it locally

```bash
cd frontend-react
npm install
npm run dev        # development server (http://localhost:5173)
npm run build      # production build
npm run lint       # ESLint
```

### Demo login

| Email | Password |
|---|---|
| haifawehbe@gmail.com | Demo1234 |

The Login page also has a **Use demo account** button. You can create your own
account on the Register page. Each account only sees its own workouts and
measurements.

## Phase 3 requirements checklist

| Requirement | Where |
|---|---|
| Vite + local Tailwind | `vite.config.js`, `src/index.css` |
| 8 Phase 2 pages converted | `src/pages/` (Home, Dashboard, Workout, ExerciseLibrary, ExerciseDetails, Measurements, Profile, EditProfile) + Login, Register |
| Reusable components with props | `src/components/` |
| Lists rendered with `.map()` and unique keys | Library cards, workout sets, measurements table, charts legend, navbar |
| React Router, dynamic route, 404, `<NavLink>` | `src/App.jsx`, `/exercises/:id`, `*` route, `Navbar.jsx` |
| Controlled inputs and validation | Login, Register, Edit Profile, Measurements, Exercise form (`src/utils/validation.js`) |
| Search, filter, sort, add, edit, delete | Exercise Library (`ExerciseLibrary.jsx`, `ExerciseForm.jsx`) |
| Reactive dashboard | `Dashboard.jsx` (counters and charts recalculate from the data) |
| Persistence in localStorage | `src/context/AppProvider.jsx`, `src/utils/storage.js` |

## Routes

| Path | Page | Needs login |
|---|---|---|
| `/login`, `/register` | Authentication | No (logged in users are redirected to `/`) |
| `/` | Home | Yes |
| `/dashboard` | Dashboard with charts | Yes |
| `/workout` | Active workout logger | Yes |
| `/exercises` | Exercise library (search, filter, sort, add, edit, delete) | Yes |
| `/exercises/:id` | Exercise details | Yes |
| `/measurements` | Add, edit and delete body measurements | Yes |
| `/profile`, `/edit-profile` | Profile | Yes |
| `*` | 404 Not Found | No |

Logged out visitors are sent to `/login` and returned to the page they wanted
after signing in.

## Component structure

```text
src/
├── components/
│   ├── MainLayout.jsx      skip link, navbar, <main>, footer, page titles
│   ├── RequireAuth.jsx     route guard for private pages
│   ├── PublicRoute.jsx     keeps logged in users out of login/register
│   ├── Navbar.jsx / Footer.jsx / PageHeader.jsx
│   ├── Button.jsx          primary, outline and danger variants (button or link)
│   ├── InputField.jsx      label, input/textarea, hint and error, linked with ARIA
│   ├── SelectField.jsx     label, select and error
│   ├── SearchBar.jsx / FilterBar.jsx / SegmentedControl.jsx
│   ├── DataCard.jsx        summary counters
│   ├── Modal.jsx           accessible dialog (focus trap, Escape, focus restore)
│   ├── ConfirmModal.jsx    "Are you sure?" dialog used before every delete
│   ├── ExerciseForm.jsx    add / edit exercise form
│   └── ExerciseImage.jsx   photo with placeholder fallback
├── context/
│   ├── AppContext.js       the context object
│   └── AppProvider.jsx     global state and actions
├── data/                   mock JSON-style seed data and shared option lists
├── pages/                  one component per route
└── utils/                  calculations.js, validation.js, storage.js
```

## State and storage

All shared state lives in `AppProvider` and is read with
`useContext(AppContext)`. Every change is saved to `localStorage`:

| Key | Content |
|---|---|
| `fwp_users` | registered accounts |
| `fwp_session` | id of the logged in account |
| `workouts_v3`, `measurements` | records of all accounts (each has a `userId`) |
| `exercises` | the exercise library |
| `fwp_prefs` | favourites and routine of each account |
| `workout_draft_<userId>` | the unfinished workout, so a refresh never loses it |

> Passwords are stored in plain text in `localStorage`. This is acceptable for
> a mock front-end project only. A real app must hash passwords on a server.

## Features by page

- **Dashboard:** summary counters, bar chart (minutes or calories, 7 or 30 days),
  muscle group donut chart, weight area chart, insights, recent workouts with
  delete confirmation. Everything updates as soon as data changes.
- **Exercise Library:** live search, muscle group filter, sort, favourites,
  "add to routine", add / edit / delete exercises with a validated form.
- **Exercise Details:** instructions, safety tips, routine and favourite
  toggles, edit and delete.
- **Workout:** name, workout timer, rest timer (starts when a set is ticked),
  exercises picked from the library (routine exercises are preloaded), add and
  remove sets, validation on finish. Finished workouts feed the dashboard.
- **Measurements:** validated add form, edit and delete rows, weight feeds the
  dashboard chart.
- **Profile / Edit Profile:** validated form, unique email check.

## Accessibility

Semantic landmarks (one `<main>` per page), skip link, labelled form controls
with `aria-invalid` and `aria-describedby`, `role="alert"` error messages,
`aria-pressed` toggles, labelled icon buttons, keyboard-accessible modals,
visible focus styles, `prefers-reduced-motion` support and a per-page
document title.

## Known limitations (planned for Phase 4)

Data comes from local seed files (no REST API yet), there are no loading
states or toast notifications, and the library is not paginated.
