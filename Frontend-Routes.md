# **User-facing routes**
# `/login`
**Log in page**
This page displays log in form
> * `GET /login`
> * `POST /login`
# `/signup`
This page displays a signup form
**Sign up page**
> * `GET /signup`
> * `POST /signup`
# `/`
* 
> * `GET /`
# `/`
This page displays the story creation form which an authorized user can create there own story as well as the navigation bar
> * `GET /stories/create`
> * `POST /stories/create`
# `/stories/:id`
This page displays a specific story along with all relevant content, comments, likes, suggested stories, author information, follow button and navigation bar
> * `GET /stories/:storyId`
> * `PUT /stories/:storyId`
> * `DELETE /stories/:storyId`
# `/users/:userId`
This page displays current profile information and an edit/delete profile button as well as a navigation bar
> * `GET /users/:userId`
> * `DELETE /users/:userId`
# `/users/:userId/edit`
This page will display a form with all current profile information in editable fields for user to update as well as a navigation bar
> * `GET /users/:userId/edit`
> * `PUT /users/:userId/edit`
