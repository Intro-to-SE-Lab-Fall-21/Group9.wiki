# User Story 1: Login

Goal: The users are able to login to their account to access their emails.

Risk: High

Priority: High

Points: 8

Description: There is a need to create a way for users to login to access their email. This will require a couple of things such as a way to enter the information in, a database to store and compare the information entered, and then give access to the emails.

Task Breakdown
1. A user database (1 or 2 if passwords are stored seperately) storing all user information (username and password) will be created
2. Program will request user information corresponding to their email.
3. Program will match the information in the user database
4. Program will grant access to the users, the emails

# User Story 2: Email Creation

Goal: The users are able to compose, edit, and send emails to any user

Risk: Low

Priority: High
Points: 7

Description: After a user logs in , they should be able to compose, edit, and send emails to any person. A variable for holding the recipient, a place to store the information/content, and a way for the email to send and arrive at the user will be required.

Task Breakdown
1. A email database for storing emails will be created for each user
2. User will select a prompt to create an email
3. Program will ask for 2 things: who to send it and what to send (content)
4. Program will send once pressed and search for the recipient

# User Story 3: Search and Forward

Goal: The users are able to search among their email and forward emails to any user

Risk: Low

Priority: Medium

Points: 4

Description: After a couple of uses, the email will be full and might require searching to find the required email. The search should be able to find the required email upon typing key words. The user might then want to send the already typed email to someone which will require a way for it to send to another user.

Task Breakdown
1. User will enter a keyword into a search bar
2. Program searches for the keywords (in the content, title, or recipient)
3. Users are given the option to forward to another user (to do so, enter the person who they'll be sending it too)

# User Story 4: Attachments

Goal: The users should be to send emails along with attachments (images, files, etc)

Risk: Low

Priority: Low

Points: 3

Description: Users might have an important document to send to other. The email should be able to hold an address to the attachment or send the attachment itself to the recipient.

Task Breakdown:
1. User will click a button asking what to send
2. User will navigate and select the attachment through file explorer
3. Program will attach the attachment to the email to be sent along with the content/email

# User Story 5: Interface

Goal: The interface should be easy to read and nice to view.

Risk: Low

Priority: low

Points: 1

Description: When viewed, users should find the interface accessible or easy to view. It should help with navigation and not interfere with the user experience.

Task Breakdown
1. Designer will design and add interesting images to 'beautify' the program and attract attention.
2. Designer will go through and inspect the design along with others. 

# User Story 6: Admin Privilege's

Goal: Admins can help and access other people's email to assist them..

Risk: High

Priority: Medium

Points: 6

Description: Admins should be able to access and help user's by gaining access to their account. This will allow them to view problems, scan documents, and even help login issues.

Task Breakdown
1. Designer will add a class of people called Admin.
2. Admin class will be designed and granted methods and commands such that they can help users.

# User Story 7: Favoriting emails

Goal: Users can favorite and track emails.

Risk: Low

Priority: Low

Points: 1

Description: Users will be able to press a button that will allow them to keep track of them email, whether it be in a separate folder or way.

Task Breakdown
1. Designer will add a folder to hold the favorited emails along with a button for the user to click on.
2. Upon being clicked by the user, the system will add the email to the folder.
3. User will be able to click on the folder to view favorited emails.

# User Story 8: Deleting emails

Goal: Users should be able to delete/remove emails from their email.

Risk: Low

Priority: Medium

Points: 4

Description: Users should be able to delete/remove emails from their email for reasons such as preventing it from clustering or making navigation simpler.

Task Breakdown
1. Designer will add a prompt/button for users to click on.
2. Upon being clicked, the system will remove the email from the file/email system.