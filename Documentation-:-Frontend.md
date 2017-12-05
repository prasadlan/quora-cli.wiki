## Features
1. [SignUp](https://github.com/prasadlan/quora-cli/wiki/Documentation-:-Frontend#signup)
2. [Login](https://github.com/prasadlan/quora-cli/wiki/Documentation-:-Frontend#login)
3. [Home](https://github.com/prasadlan/quora-cli/wiki/Documentation-:-Frontend#home)
4. [Ask Question](https://github.com/prasadlan/quora-cli/wiki/Documentation-:-Frontend#ask-question)
5. [Answer](https://github.com/prasadlan/quora-cli/wiki/Documentation-:-Frontend#answer)
6. [Follow/Unfollow](https://github.com/prasadlan/quora-cli/wiki/Documentation-:-Frontend#followunfollow)
7. [Comment](https://github.com/prasadlan/quora-cli/wiki/Documentation-:-Frontend#comment)
8. [Search](https://github.com/prasadlan/quora-cli/wiki/Documentation-:-Frontend#search)
9. [Logout](https://github.com/prasadlan/quora-cli/wiki/Documentation-:-Frontend#logout)

## SignUp
Create a new account by signing up a new user by following the steps shown below.

1. Enter full name of user.
2. Enter a unique user name for the user.
3. Enter a valid email id.
4. Enter a password
5. Click <kbd>Sign Up</kbd> button to create an account for the user.

![](https://github.com/prasadlan/quora-cli/blob/bug-fix-search-ui/gifs/signup.gif)

Do not forget these credentials as you will need them again to login !

## Login
Login using the account created above.

1. Enter username `quorauser`.
2. Enter password `password`.
3. Click <kbd>Login</kbd> button to log in.

![](https://github.com/prasadlan/quora-cli/blob/bug-fix-search-ui/gifs/login.gif)

Invalid credentials will not allow the user to login. Make sure you enter the correct username-password combination.

## Home
Home page is the live feed page where the user can view the list of questions and their answers,if any, based on the topics he subscribed to. Home page other features like:

* Upvote or Downvote a question.
* Follow or Pass a question.
* Answer a question.
* Comment on the recent answer to the question.
* Ask a new question.
* Select from a list of top topics to view questions only related to that topic.
* Search for a question based on the question text.
![](https://github.com/prasadlan/quora-cli/blob/bug-fix-search-ui/gifs/home.gif)
## Ask Question
Ask question feature is where user can post a new question. This is present as the top element on the Home page, above the list of questions feed.

1. Enter question text that needs to be answered.
2. Select the topic the question belongs to. If topic is not available, enter a topic in the field provided.
3. Click on <kbd>Ask Question</kbd> button to submit the question.

![](https://github.com/prasadlan/quora-cli/blob/bug-fix-search-ui/gifs/question.gif)

The question asked can now be seen on the `Home` page of all users who follow the topic.

## Answer
Answer feature is a separate page where you can find a list of questions from the topics followed by you. You can answer questions using this functionality. You can also answer a question from the question page.

1. Click on the <kbd>Answer</kbd> toggle button to view/hide the answer text box for a specific question.
2. Enter answer text for that question.
3. Click on <kbd>Submit Answer</kbd> button to submit your answer for the question.

Your answer can be seen on by other users who follow the topic the question belongs to on their home or question page.

## Follow/Unfollow
Follow/Unfollow is a feature on home, question and answer pages. You can follow a question and in turn the answers posted under it. 

1. Click <kbd>Follow</kbd> link to follow a question.
2. Click <kbd>Following</kbd> link to unfollow a question.

## Comment
Comment is feature on home and question pages. On home page you can comment on an answer to a question. On question page you can comment on the question itself.

1. Enter you comment text in the input box with placeholder `Add a comment...` and click on <kbd>Comment</kbd> button.

Your comment can now be seen on under the question/answer on home and question pages of that question. You can also delete or edit your comment.

1. Click on the small menu icon next to your comment and click on <kbd>Delete</kbd> option to delete your comment.
2. Click on the small menu icon next to your comment and click on <kbd>Edit</kbd> option to edit your comment. Once you edit your comment, click on <kbd>Update</kbd> button to update your changes.

## Search

Search is a feature available in all pages where you can search for a specific question based on the question text.

1. Enter the question text you want to search for in the search bar available in navigation bar at the top of every page.
2. Select the question you're looking for from the autocomplete list overview.
3. If you want a list of questions which contain the text from search bar, click on <kbd>Search</kbd> icon.

You will be redirected to question page if you choose `step 2`. You will be redirected to a search page with list of questions if you choose `step 3`.

## Filter Questions Based on Topic

You can find a finite set of topics bookmarked on your home page. You can filter questions based on their topic.

1. Click on any topic from left sub menu to get topic specific questions.
2. If topic not present in sub menu:
   1. Enter the topic text in input box that reads `Search For Topics`.
   2. Click on the topic from autocomplete list overview.

## Profile

## Logout

![](https://github.com/prasadlan/quora-cli/blob/bug-fix-search-ui/gifs/logout.gif)

Logout of the application by clicking on the user icon on top right of page and then clicking on <kbd>Logout</kbd> menu item.
