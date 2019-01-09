# API Login / Register

Users integration with API.

***

## User Register

#### GET | /auth/register?email=<email>&login=<login>&password=<password>

##### Parameters
- email | string, req
- login | string, req
- password | string, req

##### Returns
- HttpStatus CREATED (201)- If user has been created
- HttpStatus BAD_REQUEST (400)- If user hasn't been created

######

***

## User Login

#### GET | /auth/login?login=login&password=password

##### Parameters
- Login | string, req
- Password | string, req

##### Returns

Users with this credentials as JSON ex:

```
{
  "id": 1,
  "email": "user@example.com",
  "login": "user",
  "authLvl": 0
}
```
AuthLvl:
- 0 - admin
- 1 - user