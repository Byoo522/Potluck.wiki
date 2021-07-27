### Sign-up
* A user can register for the application by entering their username, full name, email, password, and confirm password
  * See a signup button that prompts inputs for username, email, password, confirm password, and complete signup button
  * See input for full name
  * See input for an email
  * See input for a password
  * See input to enter confirmed password
  * See a 'Signup' button
  * Be redirected to user home page upon successful signup

### Login
* A user can log in to the application by entering their email and password which will then redirect the user to the user's home page.
  * See input for user email
  * See input to enter password
  * See a 'Login' button
  * Redirects the user to the user home page once they click the login button with the correct username/email and password

### Dashboard
* A logged-in user can see a navbar on the top of the page consisting of the logo icon, 'Event', and logout button
  * See a 'Logout' button on user home page
  * Clicking 'Logout' will end the user's session and be redirected to the splash page
  * Clicking the logo icon will redirect the user to the user's dashboard
  * See displays of upcoming potluck events on the main page
  * User can click on any of these events and click the 'Attend' button which will prompt an 'I Will Bring' form when clicked
    * See drop down with options: Drinks, Appetizer, Main, Dessert
    * See text-area to type in what the user will be bringing
    * See input for quantity
    * See 'Complete' button

### Event
* A logged-in user can create a new potluck event by clicking on 'Event' in the navbar
  * Clicking 'Event' will trigger a new potluck event form
  * See input for Title
  * See input for Location
  * See input for Date
  * See input for Time
  * See input for max guests
  * See drop down for the event type with options: Private, Public
  * See text-area for description where the user can enter more details about the potluck event
  * See the 'Create Event' button which will post the new event to DB 
  * Be redirected to user dashboard upon creating a new event

### Comment
* A logged-in user will see a comments section under each Event display where that user may add, revise, and delete their own personal comments to the event
  * See a text area to enter a comment
  * See a 'Post' button to post a comment
  * See 'edit' and 'delete' buttons that will allow the user to revise and/or delete their comment

### Eventlist
* A logged-in user will see a 'My Events' display on the right side of the page which will include all the events that the logged-in user plan's to attend
  * See a section on the right side that displays details of the events that the user will attend
  * User will be able to only revise sections that the user had input and delete/cancel 

### Foodlist
* A logged-in user will see a food list section which will consist of the current count of drinks, appetizers, main, and dessert. The food list will also include the names of all the dishes that users have volunteered to bring and the name of the person who will provide the dish
  * See a counter: Drink, Appetizer, Main, Dessert
  * See the name of the person who will be bringing the food item