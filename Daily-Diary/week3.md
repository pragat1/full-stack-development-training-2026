# Week 3 – Asynchronous JavaScript, Error Handling and React Basics

**Training:** Full Stack Web Development (MERN), Numitech Solutions, Ludhiana  
**Period:** 6 July – 10 July 2026 (Week 3 of 6)

## Focus
How JavaScript handles time-consuming work, how to handle errors safely, and first steps with React.

## Topics covered
- **Async JavaScript:** synchronous vs asynchronous execution, `setTimeout`, `setInterval`, `clearInterval`, `async/await`, Fetch API
- **Error handling:** syntax, reference and type errors; `try...catch`; `finally`; throwing custom errors with `throw`; error handling with `async/await` and `.catch()`; best practices (validate input, show user-friendly messages, log errors)
- **React setup:** React as a frontend library; creating a project with Vite (`npm create vite@latest`, choose React and JavaScript); cleaning the starter files (`App.jsx`, `index.css`, `App.css`); installing the React snippets extension
- **useState:** adding state to functional components; counters, string state for inputs, object and array state (spread operator), updating from the previous value, rules of hooks

## Practical work and outputs
| Task | What I built | File |
|---|---|---|
| Async assignment (5 questions) | Button that shows a message after 2 seconds; interval-based counter; Start, Middle (after 2 s), End ordering with nested timeouts; fetching user data from the JSONPlaceholder API and logging the name; async functions with `try/catch` that display fetched title and body on a card | `async.html` |
| Error handling assignment (10 questions) | Questions on `try/catch` with ReferenceError and TypeError, custom errors, JSON parse failure, API failure, empty-input validation, `finally`, rejected promises, division by zero and a deliberately wrong fetch URL | `JS_Error_Handling_Notes_Assignments.pdf` |
| useState assignment (5 questions) | Counter with increase, decrease and reset; form storing name and email; show/hide toggle with boolean state; to-do list with array state; login/logout message | `React_useState.pdf` |

## Key learnings
- Asynchronous code does not block the page; results arrive later, so code that depends on them must wait using `await` or `.then()`.
- Every `fetch` call should sit inside `try/catch` (or have `.catch()`), otherwise a failed request goes unhandled.
- A state update causes a re-render, so state must never be changed directly.
- Vite gives a much faster React project setup than older tools.

## Tools used
VS Code, Node.js and npm, Vite, Chrome DevTools, JSONPlaceholder (free test API).

## Plan for next week
`useEffect`, React Router and `useContext`.

---

**Reviewed by faculty guide:** ______________________  **Date:** ____________  **Signature:** ______________
