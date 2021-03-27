# **User-facing routes**
# `/login`
**Log in page**
This page displays log in form
> * `GET /login`
***

# `/signup`
This page displays a signup form
**Sign up page**
> * `GET /signup`

***

# `/`
* This page displays the location search and the navigation bar
> * `GET /`
# `/spots`
This page displays the spot creation form which an authorized user can create there own spot as well as the navigation bar
> * `GET /spots/create`

***

# `/spots/:id`
This page displays a specific spot along with all relevant content, reviews,  and navigation bar
> * `GET /spots/:spotId`

***

# `/spots/search`
This page displays the map with a search bar, autocomplete and places existing on there as pins
> * `GET /spots/search`

***

# `/users/:userId`
This page displays current profile information as well as a navigation bar
> * `GET /users/:userId`

***

# `/users/:userId/edit`
This page will display a form with all current profile information in editable fields for user to update as well as a navigation bar
> * `GET /users/:userId/edit`

***

# `/users/:userId/bookings`
This page will display all booking associated with the user
> * `GET /users/userId/bookings`

***



