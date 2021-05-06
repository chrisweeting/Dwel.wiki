Html
---
`Get /  StaticPagesController#root`

API Endpoints
---
**Users**
* `Get /api/users/:id`

    view user account
* `Post /api/users`

    user sign up 
* `Patch /api/users/:id`

    edit user account
* `Delete /api/users/:id`

    delete user account

**Listings**
* `Get /api/listings`

    view all listings
* `Get /api/listings/:id`

    view listing details
* `Post /api/listings`
    
    create new listing
* `Patch /api/listings/:id`

    edit listing
* `Delete /api/listings/:id`

**Likes**
* `Get  /api/users/:id/likes`

    view liked listings
* `Post api/users/:id/likes`

    add listing to liked listings
* `Delete api/users/:id/likes`

    remove listing from liked listings

**Searches**
* `Get  /api/users/:id/searches`

    view saved searches
* `Post /api/users/:id/searches`

    add search to saved searches
* `Delete /api/users/:id/searches`

    remove search from saved searches

**Session**
* `Post /api/session`

    Sign in
* `Delete /api/session`

    Sign out

