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

   7. If you want to see the mysql tables in the console type
      
       `Select * from [table_name]`

       | Tables  |
       |---------|
       | Users   |
       | Posts   |
       | Tags    |
       | Courses |

   8. Run mysql.server start


**How The Database Works**

Users Table Setup: 

| id | username                       | name               | name_last  | name_first | isTeacher | points | email                          | picture                                                                                            |
|----|--------------------------------|--------------------|------------|------------|-----------|--------|--------------------------------|----------------------------------------------------------------------------------------------------|
| 1  | bdorsey@sunriseacademy.edu     | Zachary Dorsey     | Dorsey     | Zachary    | 0         | 0      | bdorsey@sunriseacademy.edu     | https://lh3.googleusercontent.com/-RiC-Ioz0Fhs/AAAAAAAAAAI/AAAAAAAAAIA/36cxHgJGL6M/photo.jpg?sz=50 |
| 2  | mzuckerberg@sunriseacademy.edu | Matthew Zuckerberg | Zuckerberg | Matthew    | 0         | 0      | mzuckerberg@sunriseacademy.edu | https://lh3.googleusercontent.com/-RiC-Ioz0Fhs/AAAAAAAAAAI/AAAAAAAAAIA/36cxHgJGL6M/photo.jpg?sz=50 |
|    |                                |                    |            |            |           |        |                                |                                                                                                    |