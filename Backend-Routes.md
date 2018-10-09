backend routes

## Root Page

+ `GET '/' StaticPagesController#root`

## API Endpoints

### users
+ `POST 'api/users'` - creates a new user
+ `GET 'api/user/:id'` - gets a user

### photos
+ `GET 'api/photo/:id'` - retrieves a photo
+ `POST 'api/photos/new'` - create/upload a new photo
+ `PATCH 'api/photos/:id/edit` - edit a photo

### search
+ `GET? 'api/search?'` - allows a user to search for pictures that match identifier