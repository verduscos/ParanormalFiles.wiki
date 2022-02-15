## Sightings
### Create Sightings
* As a registered user, I want to be able to create new sightings.
  * When I'm on the ```/sightings/new``` page:
    * I can enter my sighting details and image on a clearly laid out form and submit a new sighting.
      * So that I can share my encounter with the paranormal on the platform.

### View Sightings
* As a user, I want to be able to easily navigate to my sightings via a dropdown menu on the navbar on every page.
  * When I'm on the `/users/:id` page, I can view my sightings in a list by toggling my sightings.
* As a user, I want to be able to view recent sightings.
  * When I'm on the `/` page:
    * I can view a collection of sightings.
      * So that I can browse, read, like and/or comment on sightings.
* As a user, I want to be able to view a specific sighting and its associated comments and likes.
  * When I'm on the `/sightings/:id` page:
    * I can view details and images of the sighting and its associated comments and likes.

### Update Sightings
* As a user, I want to be able to update my sighting by clicking an Edit button associated with the sighting anywhere that sighting appears.
  * When I'm on the `/sightings/:id`, or `/users/:id` pages:
    * I can click "Edit" to visit a form with pre-populated fields, to make permanent changes to sightings I have posted.

### Delete Sightings
* As a user, I want to be able to delete my sightings by clicking a "Delete" button associated with the sighting anywhere that sighting appears.
  * When I'm on the `/sightings/:id`, or `/users/:id` pages:
    * I can click "Delete" to permanently delete a sighting I have posted.


## Comments
### Create Comments
* As a registered user, I want to be able to create new comments.
  * When I'm on the `/sightings/:id` page:
    * I want to see a form above the comment list where I can easily create a comment.
      * So that I can share my thoughts about the sighting.

### View Comments
* As a user, I want to be able to view comments.
  * When I'm on the `/sighting/:id` page, I can view my comment or any comments left by other users.

### Update Comments
* As a user, I want to be able to update my comment by clicking an Edit button associated with the comment on a sighting page.
  * When I'm on the `/sightings/:id`:
    * I can click "Edit" to have a form pop up with pre-populated fields, to make permanent changes to comments I have posted.

### Delete Comments
* As a user, I want to be able to delete my comment by clicking a "Delete" button associated with that comment on a sighting page.
  * When I'm on the `/sightings/:id`:
    * I can click "Delete" to permanently delete a comment I have posted.

## Likes 
* As a user, I want to be able to like a sighting.
  * When I'm on the `/sightings/:id`:
    * I can click "Like" to add a like to the sighting and click that "Like" a sighting.
    * I can click a highlighted "Like" button to unlike a sighting, if I previously "Liked" it.

## Categories
* As a user, I want to be able to browse sightings by categories.
 * When I'm on the `/`:
  * I can click a Category link that will take me to a collection of sightings of that particular category.

## Search
 * As a user, I want to be able to search sightings using keywords in a search bar that lives in the navbar to easily find sightings.
