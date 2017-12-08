## My Final Project can be tested by executing the following steps:
Visit the login page of my system at the following link: 
* https://webdev-marcotte-matthew.herokuapp.com/project/login

1.) In order to inspect the user to user relations of my project, do the following:
* Log into the system using any of the default users (alice, bob, charlie, or dan)
* Upon arriving on this user's profile page, you may view the user's that person "follows" and is "followed by"
* By selecting the name of any of these users you can view that user's profile information
* By selecting the "Follow" and "Unfollow" buttons, you can change the relationship between these users. You will be notified of these changes via alert as well as seeing the changes reflected on the lists

2.) In order to search through domain objects in order to find an object matching a criteria, do the following:
* Log into the system as any of the default users (alice, bob, charlie, or dan)
* Select the "Search Workouts" button located at the bottom of the profile
* Using the top search box, enter searches such as "squat", "push ups", "pull ups", etc. into the search by name field. The workouts matching that data will be returned as the only elements in the workouts list.
* Using the lower search box, enter searches such as "legs", "back", "chest", or "abs" to display only workouts matching that criteria. 

3.) To view the details of a particular domain object that has been searched for, follow these steps:
* Follow the steps of (2) in order to search for a domain object
* select the name of the object you have found in order to navigate to the object-details page
* On the details page, view additional information about that object such as an image, name, type, difficulty, and the uploader of the object.

4.) In order to view all domain objects associated with the current user:
* Log into the system using any of the default users (alice, bob, charlie, or dan)
* Upon arriving on this user's profile page, you may view the lists of workouts, diets, users, gyms, and stores the user follows.
* By selecting the name of any of these objects, you can view the details of that object

5.) To view all users related to the current user: 
* Log into the system using any of the default users (alice, bob, charlie, or dan)
* Upon arriving on this user's profile page, you may view the lists of users this account follows, as well as the list of users that follow this account
* Select the name of any of these users in order to view that user's profile page

6.) In order to inspect the relationships of a user to a domain object: 
* By following the steps of (4), you can view the details of the objects associated with any given user
* While on the details page of any given object, you have the option to "Follow" or "Unfollow" that object
* Any changes made to the relationship between a user and an object will be reflected on that user's profile page
* Select the Plus icon to above the list of followed domain object to create a new domain object
* Fill out the fields at the given creation page and select the "Add" button at the bottom of the page
* See the new item added to the list of object the user follows, as well as on the search page for items of that type

7.) In order to be able to view all users as an Admin:
* In order to access the functionality granted to an Admin, visit the login page and login using "admin" as the username and password
* Select the "Manage Users" button located at the bottom of the Admin's profile page
* Upon arrival to the Manage Users page, you can see a list of all users displayed at the top of the page

8.) In order to create a user as an Admin:
* Follow the steps of (7) in order to navigate to the Manage Users page
* Fill out the user information in the input fields of the form below the list of users and select the "Create User" button to create a user
* Note: it is required to enter a new username, password, name, and role, and optional to enter an email and rating in order to create a new user

9.) In order to update any user as an Admin: 
* Follow the steps of (7) in order to navigate to the Manage Users page
* Select any element of a user's information in the table displayed at the top of the page to see that user's information displayed in the text input areas of the page
* Edit the user's information as desired and select the "Update User" button at the bottom of the page
* As of now, the system requires you to refresh the page in order to see the changes reflected in the list of users

10.) In order to remove a user as an Admin: 
* Follow the steps of (7) in order to navigate to the Manage Users page
* Select any element of a user's information in the table displayed at the top of the page to see that user's information displayed in the text input areas of the page
* Select the "Delete User" button at the bottom of the page
* By refreshing the page, you will see your changes reflected on the list of users

11.) TO VIEW RELATIONSHIPS BETWEEN TWO DOMAIN OBJECTS:
* Log into the system using any of the default users (alice, bob, charlie, or dan)
* Select the plus sign to the right of the "Stores I Like" label to add a new store
* Fill out the store information form as desired
* Select the plus icon that corresponds to the food item you would like to add to the store
* Select the "Add Store" button at the bottom of the page
* Upon returning to the profile page, select the name of the store you just created
* After being routed to the details page of the store you selected, you can view the food objects that are associated with that store
* Select the name of any of the food items in order to view the details of that object
