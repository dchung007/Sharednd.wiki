## Users
### Sign Up
* As an unregistered user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the `/signup` page:
        * There should be a styled form allowing me to input my email, name, and password.
        * The website should log me in upon successful registration.
    * When I enter invalid data on the sign-up form:
        * The website should inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try resubmit valid inputs conveniently.

Acceptance Criteria:
* Upon clicking the `Sign Up` button, the user should be redirected to the sign up page.
    * The sign-up form should only appear and be accessible to users not currently logged in.
* If the form is submitted with invalid data, the form should re-render with error messages.
* There should be a `Log in` Navlink under the form that redirects the user to the Log in page.
* The website should log the user in after successfully submitting a sign up form, and redirect them to their personal feed.


### Demo Login
* As an unregistered user, I would like to be able to log in as a guest to explore the website and all its functionality.
    * When I'm on the `/login` page:
        * I can click on a Demo User button to log me in as a guest user.
            * So that I can test the site's features and functionality without needing any credentials.

Acceptance Criteria:
* There should be a `Demo Login` button accessible on the log in page.
* The website should log the user in as a default guest user, and redirect the user to the home page with random spots.

### Log Out
* As a logged-in user, I want to be able to log out via a log out button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to the home page.
            * So that I can easily log out and keep my information secure.

Acceptance Criteria:
* There should be a `Logout` button on the navigation bar.
* When users click the `Logout` button, log the user out and redirect them to the home page.

## Spots
### Creating a Spot
* As a logged in user, I can upload new spots to my profile...
    * So that I can share my home with other users.

Acceptance Criteria:
* There should be a `Create a Spot` button in the navigation bar allowing a logged in user to create a new spot.
* The user can input details including photos of the spot they want to post and a description.
* If the form is submitted with invalid data or file types, the form should re-render with error messages.
* If the form is submitted correctly, the user should be redirected to their profile page.

### Viewing Spots
* As a logged in user, I want to be able to browse and leave reviews on other peoples spots if I have stayed there...
    * So that I can interact with the Sharebnb community.
* As a logged out user, I will not be able to rent spots or leave reviews unless I register...
    * So I have an incentive to register and be part of the community.

Acceptance Criteria:
* There should be a gallery of spots available on my home page populated by random spots.
* The user should be able to select a specific spot and be redirected to a new page.
* A user's profile page should display all of their spots.
* The logged in user should be able to like and comment on any spot.
* The logged out user should not be able to interact or view any spot.

### Editing a Spot
* As a logged in user, I want to be able to edit my spots...
    * So that I can fix any mistakes and modify any photos or details on my spot.

Acceptance Criteria:
* There should be a button that only appears on the corresponding user's spot, allowing them to edit that spot.
* There should be a `Cancel` and `Done` button on the form that disregards all changes and saves all changes respectively.

### Deleting a Spot
* As a logged in user, I want to be able to delete my spot by clicking a `Delete` button associated with a specific spot...
    * So that I can remove unwanted spots from my profile.

Acceptance Criteria:
* Clicking the `Delete` button should prompt the user with a confirmation button.
* When the delete is confirmed, the spot should be permanently removed from the user's profile page and be unavailable on the website.
* The `Delete` button should only be available to the spot owner.

## Bookings

### Create Bookings
* As a logged in user, I can book a spot for a time period...
    * So that I can stay at other user's spots.

Acceptance Criteria:
* A button to create a booking should be under any spot.
* When clicking this button, the user can fill in the booking information and reserve a new booking.
* Once the information is filled out, the user can submit the new booking by clicking the reserve button and it will show up under the spot.  
* If the user decides not to create a booking, they can cancel it.

### Viewing Bookings
* As a logged in user, I can view bookings on a user's spot...
    * So that I can view where other people are staying at.

Acceptance Criteria:
* The user can visit any spot and view the bookings under that spot. 
* When the user is viewing a spot, there is a few bookings visible under it with a link/button to view all bookings.
* Once the user clicks the view all bookings button, they can view all bookings related to that spot.


### Updating Bookings
* As a logged in user, I can edit any bookings that I have posted...
    * So that if I change my mind on how long I want to stay at a spot, I can go ahead and update it.

Acceptance Criteria:
* There should be an edit button next to any bookings the user has made on any spot.
* When the user visits a specific spot and clicks the edit button on a booking they made, a form will pop up with a submit and a cancel button.
* The user can edit the information for the booking and click the submit button.
* Then the booking should update with the new edit in real time.
* If the user changes their mind and does not want to edit the booking any longer, they can click the cancel button and the form will go away.

### Deleting Bookings
* As a logged in user, I can delete any bookings that I have posted...
    * So that, if I change my mind, I can take down what I said.

Acceptance Criteria:
* When the user is viewing bookings on a specific post, there is a remove button next to all bookings the user has made.
* When the user clicks the remove button on their booking, it will be deleted.
* If the user decides they don't want to delete the booking anymore, they can cancel.

## Bonus Features
## Reviews

### Create Reviews
* As a logged in user, I can post reviews on a user's spot...
    * So that I can let other users know how my stay at the spot was.

Acceptance Criteria:
* An input field to create a review should be under any spot, with a post button present as well.
* When clicking this field, the user can type their review and post new review information.
* Once the information is filled out, the user can submit the new review by clicking the post button and it will show up under the spot.  
* If the user decides not to create a review, they can delete the input.

### Viewing Reviews
* As a logged in user, I can view reviews on a user's spot...
    * So that I can view what other people think of my spots or what people think about other people's spots.

Acceptance Criteria:
* The user can visit any spot and view the reviews under that spot. 
* When the user is viewing a spot, there is a few reviews visible under it with a link/button to view all reviews.
* Once the user clicks the view all reviews button, they can view all reviews related to that spot.


### Updating Reviews
* As a logged in user, I can edit any reviews that I have posted...
    * So that if I change my mind on what I wrote, I can go ahead and update it.

Acceptance Criteria:
* There should be an edit button next to any reviews the user has made on any spot.
* When the user visits a specific spot and clicks the edit button on a review they made, a form will pop up with a submit and a cancel button.
* The user can edit the information for the review and click the submit button.
* Then the review should update with the new edit in real time.
* If the user changes their mind and does not want to edit the review any longer, they can click the cancel button and the form will go away.

### Deleting Reviews
* As a logged in user, I can delete any reviews that I have posted...
    * So that, if I change my mind, I can take down what I said.

Acceptance Criteria:
* When the user is viewing reviews on a specific post, there is a remove button next to all reviews the user has made.
* When the user clicks the remove button on their review, it will be deleted.
* If the user decides they don't want to delete the review anymore, they can cancel.

