**Welcome to the boorishpenguin wiki!**

Follow the steps in Google OAuth Setup and Database Setup to run Townhall

**Google OAuth Setup:**

1. Create google dev account

2. Create project 

   - Go to [https://console.developers.google.com/project](https://console.developers.google.com/project)

   - Create a new project
    
   - **Search API Manager and enable Google+ API**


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


**Database Setup:**
 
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


**How The Database Works:**

  If you want to see the mysql tables in the console type
      
       `Select * from [table_name]`

| Tables  |
|---------|
| Users   |
| Posts   |
| Tags    |
| Courses |

Note:
 
 - Users Table

   - If a user is a student `isTeacher = 0`. If they are a teacher `isTeacher = 1`. 

   - isTeacher and points default to 0

** TownHall API **

|      URL       | HTTP Verb | Request Body |                         Result                          |
|:--------------:|:---------:|:------------:|:-------------------------------------------------------:|
| /api/users     |    GET    |    empty     |                                Return JSON of all users |
| /api/users     |    GET    |    empty     |                                Return JSON of all users |
| /api/users     |    GET    |    empty     |                                Return JSON of all users |
| /api/users     |    GET    |    empty     |                                Return JSON of all users |
| /api/users     |    GET    |    empty     |                                Return JSON of all users |
| /api/users     |    GET    |    empty     |                                Return JSON of all users |
| /api/users     |    GET    |    empty     |                                Return JSON of all users |
| /api/users     |    GET    |    empty     |                                Return JSON of all users |
| /api/users     |    GET    |    empty     |                                Return JSON of all users |
| /api/users     |    POST   |     JSON     |            Create new user* and return JSON of new user |
| /api/users/:id |    GET    |    empty     |           Return JSON of single user with matching `id` |
| /api/users/:id |    PUT    |     JSON     | Update user** with matching `id` and return JSON of user|
| /api/users/:id |   DELETE  |    empty     |  Delete user with matching `id` and return JSON of user |