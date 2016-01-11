**Welcome to the boorishpenguin wiki!**

**Google Oauth:**

1. Create google dev account

2. Create project 

   - Go to [https://console.developers.google.com/project](https://console.developers.google.com/project)

   - Create a new project
    
   - **Search API Manager and enable Google+ API**


3. Create server/config/apikeys.js:

    - Copy & Paste file below into the apikeys.js file (Insert your clientID & client secret)

              module.exports = {
                
               googleOauth: {
            
                 clientID: [INSERT CLIENT ID],
 
                 clientSecret: [INSERT CLIENT SECRET]
 
               }

             }