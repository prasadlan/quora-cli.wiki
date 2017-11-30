# User APIs

## 1. User SignUp API
To add a new user. The request and response for this API are as follows:
#### URL
```sh

```
#### Request Type
```sh

```
#### Sample Request
```sh

```
#### Sample Response
```sh

```
## 2. User Login API
To allow registered user to login. The request and response for this API are as follows:
#### URL
```sh

```
#### Request Type
```sh

```
#### Sample Request
```sh

```
#### Sample Response
```sh

```

# Question APIs

## 1. Get Questions
To get a list of all questions. The request and response for this API are as follows:
#### URL
```sh

```
#### Request Type
```sh

```
#### Sample Request
```sh

```
#### Sample Response
```sh

```
## 2. Post New Question
To post a new question . The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/question/ask/
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
  "user_id" : "quorauser",
  "is_anonymous" : "true", //or false
  "name" : "When did the great war start ?"
}

```
#### Sample Response
```sh
{
    "success": true,
    "body": {
        "id": "5a03d857ba9a7a01f2b69c8d",
        "question": "When did the great war start?",
        "user_id": "12",
        "created_on": "2017-11-09T04:23:51.301Z",
        "updated_on": "2017-11-09T04:23:51.301Z"
    },
    "msg": "Successfully saved question to db"
}

```
## 3. Edit a Question
To edit/modify an existing question. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/question/edit/
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
  "user_id" : "XYZ",
  "is_anonymous" : "true", //or false
  "name" : "When did the great war of the seven kingdoms start ?"
}
```
#### Sample Response
```sh
{
    "success": true,
    "msg": "Updated Successfully"
}

```

# Answer APIs

## 1. Answer a Question
To post an answer to a question. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/answer/put/
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
  "user_id" : "XYZ",
  "is_anonymous" : "true", //or false
  "name" : "Great war started in 1914 and lasted for 3 years!",
  "question_id" : "5a03d857ba9a7a01f2b69c8d"
}

```
#### Sample Response
```sh
{
    "success": true,
    "body": {
        "id": "5a03e9d1ba9a7a01f2b69c95",
        "answer": "Great war started in 1914 and lasted for 3 years!",
        "user_id": "XYZ",
        "created_on": "2017-11-09T05:38:25.254Z",
        "updated_on": "2017-11-09T05:38:25.254Z"
    },
    "msg": "Successfully saved answer to db"
}

```
## 2. Edit an Answer
To edit/modify an existing answer posted you. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/answer/edit/
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
  "id" : "5a03e9d1ba9a7a01f2b69c95",
  "name" : "Great war started in 1914 and lasted for 3 years!",
  "user_id" : "XYZ"
}
```
#### Sample Response
```sh
{
    "success": true,
    "msg": "Updated Succesfully"
}

```

# Follow/Unfollow APIs

## 1. Follow Question
To follow a question. The request and response for this API are as follows:
#### URL
```sh

```
#### Request Type
```sh

```
#### Sample Request
```sh

```
#### Sample Response
```sh

```
## 2. Follow Topic
To follow a topic. The request and response for this API are as follows:
#### URL
```sh

```
#### Request Type
```sh

```
#### Sample Request
```sh

```
#### Sample Response
```sh

```
## 3. Follow User
To follow a user. The request and response for this API are as follows:
### URL
#### URL
```sh

```
#### Request Type
```sh

```
#### Sample Request
```sh

```
#### Sample Response
```sh

```
## 4. Unfollow Question
To unfollow a question. The request and response for this API are as follows:
#### URL
```sh

```
#### Request Type
```sh

```
#### Sample Request
```sh

```
#### Sample Response
```sh

```
## 5. Unfollow Topic
To unfollow a topic. The request and response for this API are as follows:
#### URL
```sh

```
#### Request Type
```sh

```
#### Sample Request
```sh

```
#### Sample Response
```sh

```
## 6. Unfollow User
To unfollow a user. The request and response for this API are as follows:
#### URL
```sh

```
#### Request Type
```sh

```
#### Sample Request
```sh

```
#### Sample Response
```sh

```

# Comments APIs

## 1. Comment on question
To comment on a question. The request and response for this API are as follows:
#### URL
```sh

```
#### Request Type
```sh

```
#### Sample Request
```sh

```
#### Sample Response
```sh

```
## 2. Comment on answer
To comment on an answer to a question. The request and response for this API are as follows:
#### URL
```sh

```
#### Request Type
```sh

```
#### Sample Request
```sh

```
#### Sample Response
```sh

```