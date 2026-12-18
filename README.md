# Quotes Express (Node.js) Site

A small Express app for collecting quotes: it lists quotes stored in MongoDB and lets visitors add, replace, and delete them.

## Features

- Home page (`GET /`) lists every quote with its author.
- Add a quote with the form (`POST /quotes`).
- Replace a quote by author name (`PUT /quotes`, upserts if the author doesn't exist).
- Delete a quote by author name (`DELETE /quotes`), with a message when none are left.

## Tech stack

- Node.js (`engines.node` is 14.17.0) and Express 4
- MongoDB via the official `mongodb` driver (database and collection both named `quotes`)
- EJS templates, vanilla JavaScript (`fetch`) for update/delete
- `nodemon` for development

## Run locally

Requires Node.js and a MongoDB connection string.

```bash
npm install
export MONGODB_URI="<your MongoDB connection string>"
npm run dev        # nodemon server.js
# or: node server.js
```

The app listens on `PORT` (default `3000`): http://localhost:3000

## Project structure

```
server.js          Express server, MongoDB connection, and /quotes routes
views/index.ejs    Quote list plus add/update/delete UI
public/main.js     Client-side handlers for the update and delete buttons
public/styles.css  Styles
```

The site was originally deployed on Heroku's free tier, which has been discontinued, so there is no live demo.
