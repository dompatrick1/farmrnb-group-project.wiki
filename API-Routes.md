# `API-Routes`
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
### `/api/farms`
- `GET /api/farms` (populates the homepage with venues)
- `POST /api/farms` (creating a venue) BONUS AS OWNER
### `/api/farms/:id`
- `GET /api/farms/:id` (renders a venue that a user has clicked on, displaying more detailed information)
- `PUT/PATCH /api/farms/:id` (editing a farm) BONUS AS OWNER
- `DELETE /api/farms/:id` (deleting a farm) BONUS AS OWNER
### `/api/farms/:id/reviews`
- `GET /api/farms/:id/reviews` (Fetches and renders a list of reviews for specific farm)
- `POST /api/farms/:id/reviews` (creating a review)
- `PUT/PATCH /api/farms/:id/reviews` (updating a review)
- `DELETE /api/farms/:id/reviews` (deletes a review)
### `/`
- `GET /` (Fetches and renders the homepage)
- `POST /search` (Initiates search and renders a list of results)
### /api/reservations
- `POST /api/reservations` (create a reservation with userId and farmId)