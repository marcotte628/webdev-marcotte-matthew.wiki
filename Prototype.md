The Prototype of my project can be tested with the following actions:

In order to log in:
 - navigate to the following link to access the login page: https://webdev-marcotte-matthew.herokuapp.com/project/login
 - log into the system in the following ways:
        - log in with the following username and passwords: [alice, alice], [bob, bob], [charlie, charlie], [dan, dan]
        - navigate to the register page and create your own account

In order to test User-to-domain Object relations:
  - navigate to the search pages using one of the buttons at the bottom of the profile page, for example:
          - https://webdev-marcotte-matthew.herokuapp.com/project/user/5a0cc40d65a38e00045ab182/gen-workouts
  - search the entries by name or type by using the search fields and suggestions provided
  - select the plus icon to the far right of the list to "follow" the item (changes will be reflected on profile page) 
  - select the name of an object to navigate to the details page to see more information
  - follow or unfollow the item using the buttons on the details page (changes will be reflected on profile page)

In order to test User-to-User relations:
  Option 1:
  - navigate to Alice's profile at the following link:
           - https://webdev-marcotte-matthew.herokuapp.com/project/user/5a0cc40d65a38e00045ab182
  - select any of the users Alice is currently following
  - click "Unfollow" button at the bottom of that user's profile (see changes reflected on current page and profile page)
  - click "Follow" button at the bottom of that user's profile (see changes reflected on current page and profile page)

  Option 2:
  - navigate to either the "Search Workouts" or "Search Foods" page, found at the following links: 
           - https://webdev-marcotte-matthew.herokuapp.com/project/user/5a0cc40d65a38e00045ab182/gen-diets
           - https://webdev-marcotte-matthew.herokuapp.com/project/user/5a0cc40d65a38e00045ab182/gen-workouts
  - select any of the objects listed at the bottom of the page to navigate to the details page
  - select the poster's name (shown in blue) to navigate to that user's profile page
  - click the "Follow" button at the bottom of the page (see changes reflected on current page and profile page)
  - click "Unfollow" button at the bottom of that user's profile (see changes reflected on current page and profile page)