## Authentication

* Users can check if they're authenticated.
  - `GET api/auth`

* Users can log in.
  - `POST api/auth/login`

* Users can log out.
  - `POST api/auth/login`

* Users can sign up.
  - `POST api/auth/signup`

* An unauthorized endpoint to handle authentication failures.
  - `POST api/auth/unauthorized`

---

## Session

* Users can view all users.
  - `GET api/posts`

* Users can retrieve a specific user by their ID.
  - `GET api/users/<id>`

---

## Posts

* Users can view all posts.
  - `GET api/posts/all`

* Users can retrieve all posts created by the current logged-in user.

  - `GET api/posts/current`

* Users can retrieve a specific post by its ID.

  - `GET api/posts/<post_id>`

* Users can create a post.
  - `POST api/posts`

* Users can update a specific post by its ID.
  - `PUT api/posts/<post_id>`

* Users can delete a specific post by its ID.
  - `DELETE api/posts/<post_id>`

* Users can add media to a specific post by its ID.
  - `POST api/posts/<post_id>/medias`

* Users can delete a specific media by its ID.
  - `DELETE api/medias/<id>`

---

## Comments

* Users can retrieve all comments for a specific post.
  - `GET api/comments/<post_id>`

* Users can add a comment to a specific post.
  - `POST api/comments/<post_id>/new`

* Users can update a specific comment on a post.
  - `PUT api/comments/<comment_id>`

* Users can delete a specific comment from a post.
  - `DELETE api/comments/<comment_id>`



## Likes

* Users can retrieve all dislikes given by the currently logged-in user.
  - `GET api/likes/users/current/dislikes`

* Users can retrieve all likes given by the currently logged-in user.
  - `GET api/likes/users/current/likes`

* Users can like a specific post.
  - `POST api/likes/<post_id>/likes`

* Users can unlike a specific post.
  - `DELETE api/likes/<like_id>`

---

## Community

* Logged-in users can retrieve a list of communities they have joined.
  - `GET api/follows/following`

* Logged-in users can join a community.
  - `POST api/follows/<user_id>`

* Logged-in users can leave a community.
  - `DELETE api/follows/<user_id>`