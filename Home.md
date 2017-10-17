Welcome to the Quora wiki!

# App Server

The app server can be started by running the command

        ng serve

The server is running at https://localhost:3000

# APIs

The APIs 
 1. Save new question
    * url: http://localhost:3000/users/questions
    * Headers: Content-Type: application/json
    * Request-Body{ "question": "What is your name?" }

 2. For getting the question from database
    * url: http://localhost:3000/users/questions
    * Headers: Content-Type: application/json

 3. Storing the user data after signup
    * url: https://localhost:4200/signup
    * Headers: Content-Type: application/json
    * Request: { "username" : "john", "name": "john doe", "email" : "jdoe@abc.com", "password" : "abcdef"}  

 4. Getting the user data to authenticate the login form
    * url: https://localhost:4200/login
    * Headers: Content-Type: application/json
    * Request: { "username": "john", password: "abcdef"} 

# Database
The data is being stored in mongodb. 

We can connect to the mongodb using the command 

        "C:\Program Files\MongoDB\Server\3.4\bin\mongod.exe"

Then start the node server using 

         npm start

# Backend Repository Link

      [Quora Backend](https://github.com/suryaprasanna/quora/tree/develop)
