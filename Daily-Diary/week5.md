# Week 5 – Backend: Node.js, Express, MongoDB and Mongoose

**Training:** Full Stack Web Development (MERN), Numitech Solutions, Ludhiana  
**Period:** 20 July – 24 July 2026 (Week 5 of 6)

## Focus
Building the server side: an Express server, REST APIs, a MongoDB connection with Mongoose, CRUD operations, and a user registration API with password hashing and JWT.

## Topics covered
- **Backend setup:** create a folder, `npm init -y`, install `express` and `nodemon`, write `server.js` with a simple "Hello World" route and `app.listen` on a port
- **How the web works:** user, frontend, backend and database request/response flow
- **REST APIs:** GET (fetch data), POST (send data in the request body), PUT (update), PATCH (update specific fields), DELETE (remove); status codes 200 (OK), 400 (client error), 500 (server error)
- **Project structure:** `routes`, `controllers`, `config/db.js`, `.env`, `middleware`; middleware sits between the request and the controller and calls `next()`
- **Mongoose:** ODM, schemas and models, connection with `async/await`, connection events, environment variable for the connection string, MongoDB Atlas, common connection errors (ECONNREFUSED, authentication failed, network error)
- **CRUD with Mongoose:** `create`/`save`; `find`, `findOne`, `findById`; `updateOne`, `updateMany`, `findOneAndUpdate` with `{ new: true }`; `deleteOne`, `deleteMany`, `findByIdAndDelete`
- **User registration API:** check if the user exists, hash the password with bcrypt, save the user, issue a JWT valid for 7 days, return user data and token

## Practical work and outputs
| Task | What I built | Reference |
|---|---|---|
| Express server | Project initialised, Express and nodemon installed, server running with a Hello World route | Terminal and whiteboard notes |
| Database connection | Reusable `connectDB` function using Mongoose with the connection string in `.env` | `__Mongoose_Database_Connection_Notes-2.pdf` |
| CRUD operations | User schema and model with create, read, update and delete operations | `CRUD.pdf` |
| User API | `POST /api/users/register` with User model, controller, route, `.env` and Postman test returning the user and a token | `MERN_User_API_Notes.pdf` |

## Key learnings
- Splitting code into routes, controllers and models keeps the backend easy to maintain.
- Passwords must be hashed before saving and never stored as plain text; the connection string and JWT secret belong in `.env`, not in the code.
- `find()` returns an array while `findOne()` returns a single object.
- Postman lets each API be tested on its own before the frontend is connected.

## Tools used
Node.js, Express, nodemon, MongoDB (Compass and Atlas), Mongoose, bcryptjs, jsonwebtoken, dotenv, cors, Postman, VS Code.

## Plan for next week
Capstone project: Thread Cart e-commerce website, connecting React to the backend and database.

---

**Reviewed by faculty guide:** ______________________  **Date:** ____________  **Signature:** ______________
