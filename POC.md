The following links will bring you to the pages I created for project3:

1.) https://webdev-marcotte-matthew.herokuapp.com/project/login

2.) https://webdev-marcotte-matthew.herokuapp.com/project/user/:uid/gyms

3.) https://webdev-marcotte-matthew.herokuapp.com/project/user/:uid/stores

4.) https://webdev-marcotte-matthew.herokuapp.com/project/user/:uid/workouts/gen-workouts

5.) https://webdev-marcotte-matthew.herokuapp.com/project/user/:uid/diets/gen-diets

6.) https://webdev-marcotte-matthew.herokuapp.com/project/user/:uid/new-food

Each of these pages deal with accessing the different objects I have decided to use for this project. 

Page #1 is a page used to access the User objects. Searching for the usernames such as "matt"and "alice" will display some of the data associated with those users.

Page #2 is used in a similar way for the Gym objects. Searches like "Global Fitness" and "Golds Gym" will display results in a similar manner.

Page #3 has similar functionality as #1 and #2 for Stores. The searches "GNC" or "CVS" will show results for stores.

Page #4 is similar for the Workout objects. Searches like "squat" and "jog" will render results for this.

Page #5 operates in a slightly different way. The search "protein" will render all food items that are of type protein. Selecting one of the displayed items below the search button will bring you to another page that will display more details on those items. Similar functionality goes for the inputs "fruit" and "vegetable", but there are only one of each of this type of object at the moment.

Page #6 is where the majority of the communication with the server takes place. Entering "chicken" to the name field will take that name, and query my API for the nutritional information of that kind of food. The results of that query will be displayed in the table below the search fields. 

There is an error that has been occurring with my web application that is forcing me to click the search buttons twice in order to get the information from the server or API. I am currently working on a solution, but have not discovered it yet.
