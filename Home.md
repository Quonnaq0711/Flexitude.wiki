**# Welcome to the Flexitude!!**

## API Documentation ##

1. Authentication

- Route('/api/auth/signup', method='POST')

Create a new user and generate a CSRF token for future requests.

```json
Request Body:
{ "username": "user", "password": "password" }

Response:
{ "message": "User created successfully" }
```

- Route('/api/auth/signin', method='POST')

Sign in a user and generate a CSRF token.

```json
Request Body:

{ "username": "user", "password": "password" }

Response:
{ 
  "access_token": "jwt_token",

  "csrf_token": "csrf_token_value" 
}
Headers: {

Set-Cookie: csrf_token=csrf_token_value; 

HttpOnly; Secure;

SameSite=Strict
}
```

- Route('/api/auth/update', method='PUT')
Update the user profile (requires JWT and CSRF token).
```json
Request Body:

{ "username": "new_user", "password": "new_password" }
Headers: {

Authorization: Bearer jwt_token

X-CSRF-TOKEN: csrf_token_value
}
Response:
{ "message": "User profile updated successfully" }
```

- Route('/api/auth/delete' , method='DELETE')

Delete the user profile (requires JWT and CSRF token).
```json
Headers:{

Authorization: Bearer jwt_token

X-CSRF-TOKEN: csrf_token_value
}
Response:
{ "message": "User deleted successfully" }
```

2. Exercises CRUD

- Route('/api/exercises', method='POST')

Create an exercise (requires JWT and CSRF token).
```json
Request Body:

{ "name": "Push-up", "muscle_group": "Chest" }

Headers: {

Authorization: Bearer jwt_token

X-CSRF-TOKEN: csrf_token_value
}
Response:
{ "message": "Exercise created successfully" }
```

- Route('/api/exercises', method='GET)

Retrieve all exercises (no CSRF token needed as it's a GET request).
```json
Response:
[
  { "name": "Push-up", "muscle_group": "Chest" }, 
  { "name": "Squat", "muscle_group": "Legs" }
]
```

- Route('/api/exercises/{id}', method ='PUT')

Update an exercise (requires JWT and CSRF token).
```json
Request Body:
{ "name": "Push-up", "muscle_group": "Chest" }

Headers: {

Authorization: Bearer jwt_token

X-CSRF-TOKEN: csrf_token_value
}
Response:
{ "message": "Exercise updated successfully" }
```

- Route('/api/exercises/{id}', method='DELETE')

Delete an exercise (requires JWT and CSRF token).
```json
Headers: {

"Authorization: Bearer jwt_token",
"X-CSRF-TOKEN: csrf_token_value"
}
Response:
{ "message": "Exercise deleted successfully" }
```
3. Custom Workouts

- Route('/api/custom-workouts', method='POST')

Create a custom workout (requires JWT and CSRF token).
```json
Request Body:

{ "workout_name": "Full Body", "exercises": ["Push-up", "Squat"] }

Headers: {

Authorization: Bearer jwt_token

X-CSRF-TOKEN: csrf_token_value
}

Response:
{ "message": "Custom workout created successfully" }
```

- Route('/api/custom-workouts", method = 'GET'):

Retrieve all custom workouts (no CSRF token needed as it's a GET request).
```json
Response:
[
  { "workout_name": "Full Body", "exercises": ["Push-up", "Squat"] }
]
```

4. Gym Location
Find nearby gyms (no CSRF token needed as it's a GET request).

- Route('/api/locations", method = 'GET);
```json
Query Params: location=latitude,longitude

Response:
[
  { "name": "Gym 1", "address": "123 Main St" },
  { "name": "Gym 2", "address": "456 Elm St" }
]
```


