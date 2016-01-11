**Welcome to the boorishpenguin wiki!**

**Setup:**

**Google OAuth:**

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

**Database:**

1. Install mysql

2. Set a mysql password if you don't already have one

3. In index.js change "mypw" in line 5 to your sql password

   (Will make merging much easier if every team member has the same sql password)

4. Run mysql.server start


