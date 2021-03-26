
# **API_Routes**
This web app uses the following API routes to dynamically update the page to create a single page app feel for the user specific features
# Comments
> * A logged in user can create/delete their own comments, adding/removing it from the list of visible comments without causing a refresh/redirect
>> * `POST /api/story/:id/comments`
>> * `DELETE /api/comments/:id`
>> * `PUT /api/comment/:id`

# Likes 
> * A logged in user can like or unlike a story or comment with visible confirmation without a refresh or redirect
>> * `POST /api/stories/:id/likes`
>> * `POST /api/comments/:id/likes`
>> * `DELETE /api/stories/:id/likes`
>> * `DELETE /api/comments/:id/likes`