# Welcome to the Townhall Wiki!

## Follow the steps in Google OAuth Setup and Database Setup to run Townhall

### Google OAuth Setup:

1. Create google dev account

2. Create project 

   1. Go to [https://console.developers.google.com/project](https://console.developers.google.com/project)

   2. Create a new project
    
   3. **Search API Manager and enable Google+ API**
  
   4. Select Credentials and select your project 

   5. Add the home page url of your project to the Authorized JavaScript origins

   6. Add the callback url value from your server.js (line 40) to the Authorized redirect URIs. 
      (The callback url should be your home page url + "/auth/google/callback")

3. Create API Keys file 
  
    - Create apikeys.js in server/config

    - Copy & Paste code below into the apikeys.js file (Insert your clientID & client secret)

            module.exports = {
                
              googleOauth: {
            
                clientID: [INSERT CLIENT ID],
 
                clientSecret: [INSERT CLIENT SECRET]
 
              }

            }

    - Each team member has to add this file on their computer


### Database Setup:
 
   1. Install mysql

   2. Set a mysql password if you don't already have one

   3. In index.js change "mypw" in line 5 to your sql password

    (Will make merging much easier if every team member has the same sql password)

   4. Run mysql -u root -p & type in your mysql password

   5. Paste this in your console 

        CREATE DATABASE townhall;
        USE townhall;

   6. If you want sample data input server/db/sampledata.sql 

   7. Run mysql.server start


## How The Database Works:

  If you want to see the mysql tables in the console type
      
       Select * from [table_name]

| Tables  |
|---------|
| Users   |
| Posts   |
| Tags    |
| Courses |

Note:
 
 - Users Table

   - If a user is a student `isTeacher = 0`. If they are a teacher `isTeacher = 1`. 

   - isTeacher and points default to 0.

 - Posts Table

   - isAnswered indicates that the user feels that the question has received a useful response.

   - isAnswered is intended to apply only to question-type posts; however, adventurous client developers could theoretically use this datum to point to an answer-type post that answers the "answered question".

   - isGood indicates that the post is worth highlighting. It is toggle-able only by teacher-level users.

   - isClosed indicates that responses can no longer be made to question-type posts. It is toggle-able only by teacher-level users.

   - points and responses are cache columns.

## TownHall Server API and Routes

| URL                     | HTTP Verb | Request Body | Result                                                                                                  |
|-------------------------|-----------|--------------|---------------------------------------------------------------------------------------------------------|
| /townhall/questions     | `GET`       | empty        | Returns JSON of all question-type-posts                                                                 |
| /townhall/questions     | `POST`      | JSON<sup>1</sup>       | Creates question-type post and returns JSON of post                                                     |
| /townhall/questions/:id | `GET`       | empty        | Returns JSON of post with matching ID and all answer-type posts with the matching QuestionID            |
| /townhall/questions/:id | `POST`      | JSON<sup>2</sup>       | If user is authorized, modifies question-type post with matching ID and returns JSON with modified post |
| /townhall/questions/:id | `DELETE`    | empty        | If user is authorized, deletes question-type post with matching ID.                                     |
| /townhall/answers       | `POST`      | JSON<sup>3</sup>       | Creates answer-type post and returns JSON of post                                                       |
| /townhall/answers/:id   | `POST`      | JSON<sup>4</sup>       | If user is authorized, modifies answer-type post with matching ID and returns JSON with modified post   |
| /townhall/answers/:id   | `DELETE`    | empty        | If user is authorized, deletes answer-type post with matching ID.                                       |
| /townhall/courses       | `GET`       | empty        | Returns JSON of all courses.                                                                            |
| /townhall/tags          | `GET`       | empty        | Returns JSON of all tags.                                                                               |
| /townhall/users         | `GET`       | empty        | Returns JSON of all users.                                                                              |
| /townhall/users:id      | `GET`       | empty        | Returns JSON of user with matching ID.                                                                  |
| /auth/google            | `GET`       | empty        | Loads Google's sign-in page, then upon successful sign-in re-directs to /auth/google/callback           |
| /auth/google/callback   | `GET`       | empty        | Re-directs user to main page                                                                            |
| /user                   | `GET`       | empty        | Returns JSON of user's Google data to client                                                            |

   1. Expected properties:
    - `titl`: post title
    - `txt`: post text
    - `coursename`: name of the course (must exist in the Courses table)
    - `tagname`: name of the tag (must exist in the Tags table)
    - `uid`: the primary key of the post author's record. (An alternate search method would involve providing the author's username and altering the method to run a `find(where: {username: {author's username}} )`

   2. Expected properties:
    - `mod`: takes one of four strings:
     1. `like`: toggles a point on both the post and post author.
     2. `good`: toggles isGood state on the post and a point on the post author. Must be teacher-level user.
     3. `answered`: toggles isAnswered state on the post and a point on the post author. Must be teacher-level user or post author.
     4. `closed`: toggles isClosed state on the post. Must be teacher-level user

   3. Expected properties:
    - `txt`: post text
    - `qid`: the primary key of the question-type post that the answer is a response to
    - `uid`: the primary key of the answer-type post author's record. (An alternate search method would involve providing the author's username and altering the method to run a `find(where: {username: {author's username}} )`


   4. Expected properties:
    - `mod`: takes one of two strings:
     1. `like`: toggles a point on both the post and post author.
     2. `good`: toggles isGood state on the post and a point on the post author. Must be teacher-level user.

## Known Bugs and Issues:

- If no longer signed in does not always redirect to the sign in page. But if you try to add a question the fields will be blank (No logout)

- For security reasons, elevating users to teacher-level currently must be done at the database level.

- For consistency and content filtering reasons, users currently may not submit/add custom course or tag names.
