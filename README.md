# Wanderlust

The application is organized into two parts:

- `frontend/` contains EJS views, stylesheets, and browser JavaScript.
- `backend/` contains the Express server, routes, controllers, database models, and configuration.

## Run the application

```powershell
cd backend
npm start
```

The server reads its environment variables from `backend/.env`, renders templates from `frontend/views`, and serves assets from `frontend/public`.

To seed the local database, run `npm run seed` from `backend/`.
