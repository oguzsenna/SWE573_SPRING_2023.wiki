# Requirements for MemoryTeller

## System Requirements
1. Platform shall be available only on web.
1. Python shall be used for backend.
1. Django shall be used for frontend.
1. PostgreSQL shall be used for database.

## User Authentication Requirements
1. If the user click the sign up button then the platform shall direct user to sign up page.
1. If the user click the log in button then the platform shall direct the user to log in page.
1. In the sign-up page user shall enter valid e-mail and password.
1. Password shall be minimum 8 characters.
1. Password and Re-Type Password shall be the same for validation purposes.
1. When e-mail and password are valid, then the platform shall direct user to first entry profile page.
1. If the user click the log-in button then the platform shall direct user to the log-in page.
1. When the user enter correct e-mail and password in the log-in page then the platform shall direct user to the homepage.
1. If the user is in the sign-up page but has an account after clicking the Log in button the platform shall direct user to the log-in page.
1. If the user is in the log-in page but has no account after clicking the register button the platform shall direct user to the sign-up page.
1. When the user is in the log-in page if the user clicks the forgot password text then the platform shall direct user to create new password page.
1. If the user enters new password and re-type password correctly then the platform will set new password.
1. When the new password is set then the platform shall direct user to the log-in page.

## Profile Page Requirements

1. The users shall be able to customize profile photo.
1. The users shall be able to customize nickname.
1. The users shall be able to customize biography.
1. The users shall be able to log out from profile page.
1. The users shall be able to see their stories on profile page.
1. The users shall be able to edit their stories on profile page.

## Home page Requirements
1. The users shall be able to see other users' stories on home page.
1. The users shall be able to choose all stories.
1. The users shall be able to choose followed story tellers' stories.
1. The users shall be able to choose liked stories.

## Filter Page Requirements
1. The users shall be able to filter the stories.
1. The users shall be able to filter by title.
1. The users shall be able to filter by author.
1. The users shall be able to filter by tag.
1. The users shall be able to filter by location.
1. The users shall be able to filter by date.
1. When the users select the "1st Location Only" the platform shall let users to Add first location.
1. When the users select the "Add Two Locations" the platform shall let users to Add first and Second location.
1. The users shall be able to filter date by interval.
1. The users shall be able to filter date by before and after time.


## Story Page Requirements
1. The home page shall display 4 user stories.
1. The home page shall allow user choose between pages to see other stories.
1. The user shall be able to go add story page from homepage after clicking the plus button.
1. When the user clicks on one story the platform shall direct user to `story from homepage`.
1. The users shall be able to like the story.
1. The users shall be able to follow the story teller.
1. The users shall be able to add tags to stories.
1. The users shall be able to edit their comments.
1. The users shall be able to see other comments.
1. The users shall be able to go to homepage by clicking the back button.
1. When creating a new story, the users shall have a title of the story.
1. The users shall be able to add TAG's to the new stories.
1. The users shall be able to add location of the new story.
1. The users shall be able to add date of the new story.
1. The users shall be able to add links to the new story.
1. The users shall be able to add images to the new story.
1. The users shall be able to save the new story.
1. The users shall be able to publish the new story.

## Error Handling Requirements
1. The platform shall throw 404 not found generic page if the user encounters with error. 
1. The platform should throw `password or email is wrong` pop up if the user entered anyone of them wrong.









