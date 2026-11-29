# Week 4 – React Hooks and Routing

**Training:** Full Stack Web Development (MERN), Numitech Solutions, Ludhiana  
**Period:** 13 July – 17 July 2026 (Week 4 of 6)

## Focus
Side effects with `useEffect`, multi-page navigation with React Router, and sharing data with `useContext`.

## Topics covered
- **useEffect:** side effects (API calls, timers, event listeners); three cases: no dependency array (runs after every render), empty array (runs once on mount), array with values (runs when they change); multiple dependencies; cleanup functions; mapping to class lifecycle methods; avoiding the infinite-loop mistake; fetching data on load
- **React Router:** multi-page behaviour in a single-page app; installing `react-router-dom`; wrapping the app in `BrowserRouter`; `Routes` and `Route`; `Link` and `NavLink`; `useNavigate` for redirects; `useParams` for dynamic routes; a catch-all route for 404 pages
- **useContext:** the prop-drilling problem; `createContext`, `Provider` and `useContext`; typical uses (auth, theme, cart, language); limitations, with Redux Toolkit or Zustand for larger apps

## Practical work and outputs
| Task | What I built | File |
|---|---|---|
| useEffect assignment (4 questions) | Page title that updates with a click counter; window width tracker with a cleaned-up resize listener; user list fetched from an API; auto timer with interval cleanup | `react_useEffect_assignment.docx` |
| Routing assignment (2 questions) | Three-page site (Home, About, Contact) with a navbar that changes pages without a reload; dynamic `/user/:id` page that displays the id from the URL | `React_Routing_Notes.pdf` |
| Context practice | Theme shared from `App` to a nested component without passing props | `useContext_Hook.pdf` |

## Key learnings
- A cleanup function in `useEffect` is needed for timers and listeners, otherwise they keep running after the component is gone.
- Updating state inside an effect that has no dependency array causes an infinite loop.
- `Link` changes pages without a reload, which a normal `<a>` tag does not.
- Context removes prop drilling, but frequent updates can cause many re-renders.

## Tools used
VS Code, Vite React project, `react-router-dom`, Chrome DevTools, JSONPlaceholder.

## Plan for next week
Backend development: Node.js, Express, REST APIs, MongoDB and Mongoose.

---

**Reviewed by faculty guide:** ______________________  **Date:** ____________  **Signature:** ______________
