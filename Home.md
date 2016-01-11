**Welcome to the boorishpenguin wiki!**

Follow the steps in Google OAuth Setup and Database Setup to run 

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

5. Paste this in your console `CREATE DATABASE townhall; USE townhall;`

6. Input sample data into your console: 

`
        insert into courses values (default, '--- Math ---'), (default, 'Algebra'), (default, 'Precalculus'), (default, 'Statistics'), (default, 'Calculus'), (default, '--- Language Arts ---'), (default, 'English'), (default, 'American Literature'), (default, 'Honors English'), (default, '--- Science ---'), (default, 'Biology'), (default, 'Chemistry'), (default, 'Earth Science'), (default, 'Physics'), (default, '--- History ---'), (default, 'American History'), (default, 'Western Civ.'), (default, 'World History'), (default, '--- Civics ---'), (default, 'Economics'), (default, 'Geography'), (default, 'Government'), (default, '--- General ---');

insert into tags values (default, 'Lesson'),
(default, 'Homework'),
(default, 'Quizzes/Tests'),
(default, 'General');

insert into users values
(default, 'mmeyer@sunriseacademy.edu', 'Melissa Meyer', 'Meyer', 'Melissa', default, default, 'mmeyer@sunriseacademy.edu', '100001.jpg'),
(default, 'bdorsey@sunriseacademy.edu', 'Zachary Dorsey', 'Dorsey', 'Zachary', default, default, 'bdorsey@sunriseacademy.edu', '100002.jpg'),
(default, 'tbrook@sunriseacademy.edu', 'Timothy Brook', 'Brook', 'Timothy', default, default, 'tbrook@sunriseacademy.edu', '100003.jpg'),
(default, 'bellison@sunriseacademy.edu', 'Belle Ellison', 'Ellison', 'Belle', default, default, 'bellison@sunriseacademy.edu', '100004.jpg'),
(default, 'mzuckerberg@sunriseacademy.edu', 'Matthew Zuckerberg', 'Zuckerberg', 'Matthew', default, default, 'mzuckerberg@sunriseacademy.edu', '100005.jpg'),
(default, 'ttucci@sunriseacademy.edu', 'Tiffany Tucci', 'Tucci', 'Tiffany', default, default, 'ttucci@sunriseacademy.edu', '100006.jpg'),
(default, 'mbeniov@sunriseacademy.edu', 'Marc Beniov', 'Marc', 'Beniov', default, default, 'mbeniov@sunriseacademy.edu', '100007.jpg'),
(default, 'rjacobs@sunriseacademy.edu', 'Raul Jacobs', 'Jacobs', 'Raul', default, default, 'rjacobs@sunriseacademy.edu', '100008.jpg'),
(default, 'jweiner@sunriseacademy.edu', 'Jennifer Weiner', 'Weiner', 'Jennifer', 1, default, 'jweiner@sunriseacademy.edu', '100009.jpg');

INSERT INTO posts (text,UserId,CourseId,TagId,title) VALUES ("Phasellus vitae mauris sit amet lorem semper auctor.",5,12,4,"et magnis dis"),("mauris, rhoncus id, mollis nec, cursus a, enim.",2,10,2,"dolor sit amet,"),("sit amet ornare lectus justo eu arcu. Morbi",2,13,4,"lectus quis massa."),("magna. Cras convallis convallis dolor. Quisque tincidunt pede",2,20,1,"nunc est, mollis"),("tellus. Phasellus elit pede, malesuada vel, venenatis vel,",5,22,4,"lectus rutrum urna,"),("eros turpis non enim. Mauris quis turpis vitae",2,21,1,"lorem semper auctor."),("accumsan convallis, ante lectus convallis est, vitae sodales",3,1,2,"a, aliquet vel,"),("Cras pellentesque. Sed dictum. Proin eget odio. Aliquam",5,17,2,"ante ipsum primis"),("tincidunt congue turpis. In condimentum. Donec at arcu.",8,17,3,"sit amet risus."),("Donec non justo. Proin non massa non ante",8,9,3,"Praesent eu nulla");

`

Run mysql.server start

5. 
