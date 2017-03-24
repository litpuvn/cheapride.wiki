

**Base URL** - http://localhost:8080/cheapRide (This will point to actual server which will be updated later)

***

**Endpoints**
***


1.  POST - /register

request body - {
                 "username" : "smith",
                 "password" :"smith123"
               }

response -

Registered 
Status Code - 201 Created
{
"message": "You are authorized to access",
"token": "d769d518-8fc9-401d-8915-60689aea9534"
}

User already exist
Status Code - 400 Bad Request
{
"message": "alreadyRegistered",
"token": null
}

***

2. POST - /login
request body - 
{
"username" : "smith",
"password" :"smith123"
}

response -

Status Code - 200 Ok
{
"message": "You are authorized to access",
"token": "971194a4-06ac-41b9-aa3d-215028c92645"
}

Status Code - 400 Bad Request

{
"message": "You are not authorized to access",
"token": null
}
