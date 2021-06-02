## Database Schema
![Database Schema](https://raw.githubusercontent.com/bstetzer32/Biohacked/main/images/database_schema.jpeg)
## Backend Routes
### Users
```GET /api/users/```

- Returns the information for all users


```GET /api/users/:id```

- Returns the information for one user

## Sessions

```GET /api/auth/```

- Returns the information for the logged in user


```POST /api/auth/signup```

- Signs a new user up


```POST /api/auth/login```

- Logs in a user

```DELETE /api/auth/```

- Logs out a user

## Routines

```POST /api/routines/```

- Sumbits a questionaire to create a workout routine

```GET /api/routines/:id```

- Loads a routine for a user

```DELETE /api/routines/:id```

- Deletes a routine

```GET /api/routines/:id/results```

- Loads all results for routine

```PUT /api/routines/:id/results/:id```

- Update result for routine

```POST /api/routines/:id```

- Records routine results

## Workouts

```PUT /api/workouts/:id```

- Update workout

```DELETE /api/workouts/:id```

- Deletes a workout

```GET /api/workouts/:id/results```

- Loads all results for workout

```PUT /api/workouts/:id/results/:id```

- Update result for workout

```POST /api/workouts/:id```

- Records workout results

## Exercises

```GET /api/exercises/:id```

- Proxy exrx.net api query to load info relating to exercise

```GET /api/exercises/:id/results```

- Loads all results for exercise

```PUT /api/exercises/:id/results/:id```

- Update result for exercise

```POST /api/exercises/:id```

- Records exercise results

```DELETE /api/exercises/:id```

- Deletes an exercise

