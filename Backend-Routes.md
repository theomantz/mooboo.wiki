# Backend Routes 

## HTML 

* `GET/` `StaticPagesController#root`

## API Endpoints 

### **`users`**
* `GET /api/users`- returns user information for user search and viewing a users created boards
* `POST /api/user`- creates a new user / sign up

## **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## **`boards`**
* `GET /api/boards` - returns boards as specified by params
* `GET /api/boards/:id` - returns a board
* `POST /api/boards` - creates a board
* `PATCH /api/boards/:id` - edits a board
* `DELETE /api/boards/:id` - deletes a board

## **`pins`**
* `GET /api/pins` - returns pins as specified by params
* `GET /api/pins/:id` - returns a pin
* `POST /api/pins` - creates a pin
* `PATCH /api/pins/:id` - edits a pin
* `DELETE /api/pins/:id` - deletes a pin