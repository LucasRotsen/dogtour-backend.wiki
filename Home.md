# DogTour's API Documentation

## Existing endpoints:

* Create user
* Login user
* Get user
* Create dog
* Get dog
* Get user's dogs


***

>### Create user
>*Url: \<hostname>:8000/api/user*

>Request body:

>`"email":"<string: email>",`\
>`"password":"<string: password>",`\
>`"name":"<string: name>",`\
>`"role":"<string: role {dono, passeador}>"`

***

>### Get user 
>*Url: \<hostname>:8000/api/user/<string: user_id>*

>Response:

>`"email":"<string: email>",`\
>`"name":"<string: name>",`\
>`"role":"<string: role {dono, passeador}>"`

***

>### Login user
>*Url: \<hostname>:8000/api/login*

>Request body:

>`"email":"<string: email>",`\
>`"password":"<string: password>"`

***

>### Create dog
>*Url: \<hostname>:8000/api/dog*

>Request body:

>`"user_id":"<string: user_id>",`\
>`"name":"<string: name>",`\
>`"sex":"<string: sex>",`\
>`"size":"<string: size>",`\
>`"temper":"<string: temper>"`

***

>### Get dog
>*Url: \<hostname>:8000/api/dog/<string: dog_id>*

>Response:

 >`"name":"<string: name>",`\
 >`"sex":"<string: sex>",`\
 >`"size":"<string: size>",`\
 >`"temper":"<string: temper>"`

***

>### Get user's dogs
>*Url: \<hostname>:8000/api/user/<string: user_id>/dogs*

>Response:

>`"dog_id:" {`\
 >`"name":"<string: name>",`\
 >`"sex":"<string: sex>",`\
 >`"size":"<string: size>",`\
 >`"temper":"<string: temper>"`\
 >`}
`
***

>### Get all users by role
>*Url: \<hostname>:8000/api/users/<string: role>*

>Response:

>`"user_id:" {`\
 >`"name":"<string: name>",`\
 >`"email":"<string: sex>",`\
 >`"role":"<string: size>",`\
 >`...`\
 >`}`

***

>### Rate user
>*Url: \<hostname>:8000/api/user/rate*

>Request body:

>`"user_id":"<string: user_id>",`\
>`"rating":"<string: rating { 0 =< rating =< 5}>"`

***