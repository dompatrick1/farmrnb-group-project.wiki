# `API-Routes`
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
### `/api/venues`
- `GET /api/venues` (populates the homepage with venues)
- `POST /api/venues` (creating a venue) BONUS AS OWNER
### `/api/venues/:id`
- `GET /api/venues/:id` (renders a venue that a user has clicked on, displaying more detailed information)
- `PUT/PATCH /api/venues/:id` (editing a venue) BONUS AS OWNER
- `DELETE /api/venues/:id` (deleting a venue) BONUS AS OWNER
### `/api/venues/:id/reviews`
- `GET /api/venues/:id/reviews` (Fetches and renders a list of reviews for specific venue)
- `POST /api/venues/:id/reviews` (creating a review)
- `PUT/PATCH /api/venues/:id/reviews` (updating a review)
- `DELETE /api/venues/:id/reviews` (deletes a review)
### `/`
- `GET /` (Fetches and renders the homepage)
- `POST /search` (Initiates search and renders a list of results)
### /api/reservations
- `POST /api/reservations` (create a reservation with userId and venueId)