# DecodeLabs — Course Selector (Frontend, Backend & Database)

Part of the **DecodeLabs Internship Program (2026)** — Full Stack Development Track.

A combined single-repo project where users can register, log in, browse available courses, and save their enrolled selections. Built with HTML, CSS, Vanilla JavaScript, Node.js, Express, and MongoDB (Mongoose).

---

## What it does

### Frontend
- **Register** — new users create an account with a username and password via the Register tab. The form sends a POST request to the backend and shows a success or error message.
- **Login** — existing users log in with their credentials. On success, the dashboard loads.
- **Course dashboard** — after login, 10 available courses are displayed as cards.
- **Select courses** — clicking a card toggles it selected or deselected. Selected cards are visually highlighted.
- **Save selections** — a Save button sends the selected course IDs to the backend via POST. The backend updates the user's document in MongoDB.
- **Sidebar — My Courses** — enrolled courses appear as a list in the sidebar. Each entry has a remove button that sends a DELETE request to the backend and deselects the card.
- **Saved data persists** — when the user logs back in, the frontend fetches their saved course IDs from the backend (GET request) and pre-highlights the previously enrolled cards.
- **Category filters** — sidebar buttons filter the course grid by category (All, Programming, AI/ML, Data, Infrastructure, Security).
- **Mobile-responsive** — layout shifts between single-column (mobile), two-column (tablet), and three-column (desktop) using CSS Grid. A hamburger menu handles navigation on small screens.

### Backend API
- **Serves the frontend** — `express.static(__dirname)` serves `index.html`, `styles.css`, and `script.js` directly from this directory at `http://localhost:3000`.
- **Register** — validates that username and password are present and password is at least 6 characters, checks MongoDB for duplicate usernames, then creates a new user document.
- **Login** — queries MongoDB for a user matching both username and password. Returns the user's name on success or a 401 error on failure.
- **Logout** — receives the logout signal from the frontend and responds with success.
- **Save courses** — receives an array of course IDs from the frontend and updates the user's `enrolledCourses` field in MongoDB using `findOneAndUpdate`.
- **Get enrolled courses** — on login, the frontend calls this with the username as a query parameter. The backend finds the user in MongoDB and returns their `enrolledCourses` array.
- **Remove a course** — takes a course ID from the URL and the username from the request body, then removes that ID from the user's `enrolledCourses` array in MongoDB using the `$pull` operator.
- **Database connection** — `db.js` connects to MongoDB at startup using the URI from `.env`. All routes use `async/await` with `try/catch` to handle database errors without crashing the server.

### Database
- Stores user accounts (`username`, `password`, `name`) in MongoDB
- Stores each user's enrolled course selections (array of course IDs)

---

## Tech used

- **Frontend:** HTML5 (semantic elements), CSS3 (Grid, Flexbox, custom properties, `clamp()`), Vanilla JavaScript (fetch API, `localStorage`, DOM manipulation)
- **Backend:** Node.js, Express
- **Database:** MongoDB (`localhost:27017`), Mongoose (ODM)

---

## API Endpoints

| Method | Route | Body | What it does |
|---|---|---|---|
| `POST` | `/api/register` | `{ username, password }` | Create a new user account |
| `POST` | `/api/login` | `{ username, password }` | Log in |
| `POST` | `/api/logout` | — | Log out |
| `POST` | `/api/courses/enroll` | `{ username, courseIds: [] }` | Save enrolled courses |
| `GET` | `/api/courses/enrolled?username=` | — | Get enrolled courses for a user |
| `DELETE` | `/api/courses/enroll/:id` | `{ username }` | Remove one course |

---

## Database Schema — User

```
Host:       localhost
Port:       27017
Database:   decodelabs
Collection: users
```

```
{
  username:        String   (required, unique)
  password:        String   (required)
  name:            String
  enrolledCourses: [Number] (array of course IDs, default: [])
}
```

## CRUD operations in use

| Operation | Route | Mongoose method |
|---|---|---|
| Create | `POST /api/register` | `User.create()` |
| Read | `POST /api/login` | `User.findOne()` |
| Read | `GET /api/courses/enrolled` | `User.findOne()` |
| Update | `POST /api/courses/enroll` | `User.findOneAndUpdate()` |
| Delete | `DELETE /api/courses/enroll/:id` | `User.findOneAndUpdate()` with `$pull` |

---

## Files

```
index.html          Main page — login/register + dashboard
styles.css          All styles
script.js           All frontend JS logic
server.js           Express server and API routes
db.js               Connects to MongoDB using the URI from .env
models/
  User.js           Mongoose schema and model for users
package.json        Node.js dependencies and scripts
package-lock.json   Locked dependency tree
ARCHITECTURE.md     Original architecture diagram (multi-folder layout)
.env                MONGO_URI (not committed)
```

---

## How to run

1. Make sure MongoDB is running on `localhost:27017` and set `MONGO_URI` in `.env`
2. Install dependencies and start the server:
   ```bash
   npm install
   node server.js
   ```
3. Open `http://localhost:3000` in your browser

---

*DecodeLabs Internship — 2026*
