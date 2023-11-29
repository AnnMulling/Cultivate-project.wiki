## User Stories

### User
### Sign Up
* An unregistered user can signup via a signup form
  * on the `/signup` page:
    * They are able to enter their email, username, and preferred password on a clearly laid out form.
    * The website to log the user in upon successful completion of the sign-up form.
       * The user can seamlessly access the site's functionality
  * When they enter invalid data on the sign-up form:
    * The website informs the user of the validations they failed to pass and repopulate the form with valid entries (except their password).
    * They can try again without needing to refill forms they entered valid data into.

### Log In
* As a registered and unauthorized user, the user is able to log in to the website via a log-in form.
  * on the `/login` page:
    * They are able to enter their email and password on a clearly laid out form.
    * The website to log the user in upon successful completion of the lob-up form.
       * The user can seamlessly access the site's functionality.

  * When they enter invalid data on the log-up form:
    * The website to inform them of the validations they failed to pass, and repopulate the form with their valid entries (except their password).
      * so that they can try again without needing to refill the forms they entered valid data into.

### Demo User
* As an unregistered and unauthorized user. The user is able to find and clear button on both the `/signup` and `/login` pages to allow them to visit the site as a guest without signing up or logging in.
  * When they are on either the `/signup` or `/login` pages
    * They can click on a Demo User button to log me in and allow me access as a normal user.
    * They can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As logged-in users,  they are provided with an easy-to-find log-out button on the navigation bar.
  * While they are on any page of the site:
     * They can log out of their account and be redirected to the home page.
        * So that they can easily log out to keep their information secure.


### 1. Task Board
## Create a task board 
* Logged-in users can create personal a board and set the board either to public or private
  * When they are on the `/users/:id/boards`:
    * User can add multiple lists to their board
    * User can add multiple cards to their lists

## Update 
* Logged-in users can  make an update on or edit their lists and cards
  * When they are on the `/users/:id/boards/:id`:
    * User can edit their lists and cards on the lists 
      * change title or description

## Delete
* Logged-in users can  delete their lists, cards, and board
   * When they are on the `/users/:id/boards/:id`:
    * Users can delete the board they own



### 2. Starred / Prioritized Tasks Board 
## Create a starred board
* Logged-in users can create a starred board. The board contains all the cards(tasks) they want to prioritize.  
  * When they are on the `/users/:id/starred_board/`
     * User can add their desired cards (from their regular board) to this board. 
     * User can create lists and add cards to the board
  


### 3. Set-time to finish 
## Set time to stay focused
* Logged-in users can interact with the feature. 
  * When they are on the `/users/:id/set_time/`
     * User can choose to interact with the feature in 2 ways:
        * Planting tree
        * Baking cookies/cake
     * User can choose to stop the time or leave the page
        * Tree will die
        * Cookies/Cake will not be cooked