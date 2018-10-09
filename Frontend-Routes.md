Component organization tree:

+ `Root`
  - `App`
    + `Nav bar` (includes user auth)
    + `(components` render here)
    + `Footer` (for pages without infinite scroll)

Possible Components
1. `/photo/:id/edit`
   + `EditPhotoForm`
2. `/photo/new`
   + `CreatePhotoForm`
3. `/photo/:id`
   + `PhotoShow`
4. `Login/Signup`
   + `SessionForm`
5. `user/:id`
   + `UserShow`
6. `/search?`
   + `SearchBar`

frontend routes

+ `/photo/:id` - access a particular photo
+ `/photo/:id/edit` - edit a particular photo
+ `/photo/new` - upload a photo
+ `/user/:id` - access a particular user profile (but on the website it's just /:id for users?)
+ `/login` - login to an account
+ `/signup` - create a new user
+ `/search?` - search functionality
+ `about.500px.com/` - about the site

bonus - discover routes

+ `/editors`
+ `/popular`
+ `/upcoming`
+ `/fresh`