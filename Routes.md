## Routes
### `/`
#### Home page
This page renders the home page regardless if a user is logged in or not.
A list of venues would be rendered on the home page with their information (defined later, but maybe ratings and reviews. NOT location) displayed
- `GET /`
___
### `/venues`
#### Venues Page
If logged in, this page displays the a list of venues for the user to choose from based off of location.
If logged out, a login form (with a signup button) will pop up on the user's screen 
- `GET /Venues`
### `/venues/:id`
#### Venue page of venue{id}
This page displays the information for a currently selected venue
- `GET /venues/:id`
### `/venues/:id/reviews`
#### Review page of venues{id}
This page displays all the reviews for a specific venue
- `GET /venues/:id/reviews`