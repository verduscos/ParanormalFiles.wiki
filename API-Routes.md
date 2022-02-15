## Sightings
* `GET /sightings/` Returns all sightings
* `GET /sightings/:id` Returns a single sighting
* `GET /sightings/:id/images` Returns a sighting's images
* `POST /sightings` Create a new sighting.
* `PUT /sightings/:id` Update a sighting's details.
* `DELETE /sightings/:id` Update a sighting's details.

## Comments
* `GET /comments/:sighting_id` Returns all comments single sighting
* `POST /comments/:sighting_id` Create a new comment on a specific sighting.
* `PUT /comments/:comment_id` Update a comment on a sighting.
* `DELETE /comments/:comment_id` Delete a comment.
