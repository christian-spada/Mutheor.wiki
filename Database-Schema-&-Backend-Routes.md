# Database Schema & Backend Routes

## Database Schema

<img width="1620" alt="Screenshot 2023-07-11 at 9 33 46 AM" src="https://github.com/christian-spada/Mutheor/assets/63130100/19f3a9ba-0f1d-43bb-a24c-e51ee979eab6">

## Backend Routes

### Users

`GET /api/users/`
  * Returns all users

`GET /api/users/:userId`
  * Return single user

### Sessions

`GET /api/auth/`
  * returns the info for the logged in user

`POST /api/auth/signup`
  * Signs a new user up

`POST /api/auth/login`
  * Logs in a user

`DELETE /api/auth/`
  * Logs out a user

### Instruments

`POST /api/users/:userId/instruments`
  - create new user instrument

`GET /api/users/:userId/instruments`
  - all user instruments

`GET /api/users/:userId/instruments/:instrumentId`
  - single user instrument

`PUT /api/users/:userId/instruments/:instrumentId`
  - update instrument

`DELETE /api/users/:userId/instruments/:instrumentId`
  - delete instrument

### Goals

`POST /api/users/:userId/goals`
  - create user goal

`GET /api/users/:userId/goals`
  - get all user goals

`GET /api/users/:userId/goals/:goalId`
  - get single goal

`PUT /api/users/:userId/goals/:goalId`
  - edit user goal

`DELETE /api/users/:userId/goals/:goalId`
  - delete goal

### Practice Sessions

`POST /api/users/:userId/sessions`
  - create new user session

`GET /api/users/:userId/sessions`
  - get all user sessions

`GET /api/users/:userId/sessions/:sessionId`
  - get single session

### Repertoire

`GET /api/users/:userId/repertoire`
  * get all songs in user's repertoire

`POST /api/users/:userId/repertoire`
  * Create a new song for user's repertoire

### Achievements

`GET /api/users/:userId/achievements`
  * get all of user's achievements

`POST /api/users/:userId/achievements`
  * Create a new user achievement