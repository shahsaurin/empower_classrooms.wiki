### NOTE:
The database and server are hosted on Heroku and not AWS due to some issues. Initially the app data may take time to load. Please monitor your 'Networks' tab from browser developer tools and wait for any pending request to be completed. Otherwise the app may appear as broken even if it is not actually!


### Introduction:
The application has 4 types of users: Teacher, Volunteer, Donor, and Admin.

The following types of users have already been created with the username/password pairs as follows:
Use Radio buttons while registering/loggin in to select user type.
1) Teacher: alice/alice
2) Volunteer: bob/bob
3) Donor: charlie/charlie **(EXTRA)**
4) Admin
 
Following are the domain objects in this project:
1) Schools
2) Projects
3) Messages **(EXTRA)**

Testing Functional requirements:
1) User to user Relation: 
This relationship is implemented in the form of messaging capability. The following pairs can send and receive messages from each other: Teacher<-->Volunteer, Donor<-->Volunteer.

**Steps**: Login into the account of a user using the credentials mentioned above (or you may register yourself as a new user). On the left, select the option to 'Contact a Teacher', 'Contact a Volunteer' or 'Contact a Donor' as applicable by user-type. You will find a list of available recipients to whom you can send a message. Messages sent and received are then available in the 'Sent messages' and 'Received messages' tabs of the respective user's account home.

2) A user searches for a list of domain objects that match a criteria:
On the application landing page (without logging in), you can search for projects available from our third-party API provider: Donorschoose.org. Enter a search query that can be based on city, project name, topic etc. and click on the search icon. A list of projects is displayed.

3) A user views all domain objects related to the user: 
* A teacher (who belongs to a school already existing in the database) can log in into his/her account and start a new project for the school they are a part of by clicking on 'Start New Project'. The projects they create can be viewed as a list from their account dashboard by clicking 'View Created Projects' tab. A teacher can also send and receive messages to/from volunteer and can view the received and sent messages.

* A volunteer can see all the pending projects that need approval in the list of 'Pending Projects' and can click on the approve button for the project he/she wishes to approve. After the approval, the project appears in the list of 'Approved projects'. A volunteer can send/receive messages to/from teachers and donors and can view them.

* A Donor can view all the approved projects available as a list and can send/receive messages to/from volunteers.

4) A user views all other users related to the user:
Each user can see other users when they wish to send messages (by clicking on 'Contact a teacher', 'Contact a volunteer' or 'Contact a donor' as applicable by user type)
Teacher: Can see volunteers
Volunteer: Can see teachers and donors both.
Donor: Can see volunteers.

5) A user related to a domain object:
* A teacher belongs to a school: A school can have many teachers. The list of schools and teachers can be viewed by the admin.
* A teacher creates a project: Once a teacher logs in, he/she can start a new project by clicking on the 'Start New Project' tab.
* A volunteer approves a project: A volunteer has access to a list of pending projects as well as approved projects from his account home. The volunteer can simply go to the list of pending projects and can approve the projects that he/she wants to. Those projects will then appear in the list of approved projects.
* A donor funds a project: The donor sees a list of approved projects in the 'Available Projects' tab in his/her account home. They can then choose to donate an amount to the project of their choice.
* Teacher/volunteers/donors can view/send/receive messages: All types of users (except admin) can send and receive messages from other types (as applicable) of users.

6) A domain object related to another domain object:
Many projects can be initiated for the same school. This can be done by any teacher belonging to that specific school.

7) An 'admin' user can CRUD any type of user and domain object.

## **USE CASES**

### Use case 1: Test User-User relation
Messages sending exists between the following pairs: Teacher<-->Volunteer, Donor<-->Volunteer.
1. Teacher(alice/alice) / Donor(bob/bob) logs into their account.
2. From the left tabs section, click on 'Contact a Teacher', 'Contact a Volunteer' or 'Contact a Donor' (based on the currently logged in user).
3. Type a message to the user of your choice and click on 'Send'.
4. The message now appears in the 'Sent Messages' of currently logged-in user and 'Received Messages' of actual user to whom it was sent.

### Use case 2: Search for domain object using search
1) On the homepage of the application, type in the search box any location, topic, zip for the project (Example: Boston, computers, 02215, etc). Click on the search icon. The results will display.

### Use case 3: User views all related domain objects
1) If a teacher (alice/alice) logs in, she can see the list of projects that she has created by clicking on 'View created projects' tab from the left.
2) If a volunteer (bob/bob) logs in, he can see the list of projects that are pending and list of projects that are approved by clicking on the 'View pending projects' and 'View approved projects' tabs from the left.
3) If a donor (charlie/charlie) logs in, he can see a list of approved projects by clicking on 'Available Projects' tab from the left.
4) Teachers, volunteers and donors can all see messages that they have received by clicking on 'Received Messages' tab or sent messages by clicking 'Sent Messages' tab from the left.

### Use case 4: User views all other users related to the user
1) A teacher(alice/alice) who has logged in can click on 'Contact a Volunteer' where a list of volunteers is displayed who can be contacted.
2) A volunteer(bob/bob) who has logged in can click on 'Contact a Teacher' and 'Contact a Donor' where a list of teachers and donors is displayed who can be contacted.
3) A donor(charlie/charlie) who has logged in can click on 'Contact a Volunteer' where a list of volunteers is displayed who can be contacted.

### Use case 5: Test a user related to a domain object
1) A teacher(alice/alice) can create a 'project' by clicking on 'Start New Project' tab from the left of account home.
2) A volunteer(bob/bob) can 'approve' a project by going to the list of 'Pending Projects' and then clicking on 'Approve' on the ones that he/she wants to approve.
3) A donor(charlie/charlie) can 'fund' a project by clicking on 'Available Projects' tab from the left of Donor account and then entering the amount and clicking on 'Donate' on the ones that he/she wants to fund.
4) All the users can send messages to other users (as applicable; based on user type).

### Use case 6: Test a domain object related to another domain object
1) Create a school if it doesn't exist.
2) Log in as a teacher(bob/bob) (who belongs to a school) and create projects as required. These projects then are said to be the projects for the school.

### Use case 7: Test an admin creates a user
1) Log in as admin/admin and select the admin radio button.
2) Select the user type that you'd like to add from the tabs on the left.
3) Select 'New <user type>' tab from the tab on the right.
4) Select the appropriate radio button and fill the details and click on Register button below. The user is created.

### Use case 8: Admin lists users
1) Log in as admin/admin and select the admin radio button.
2) Select the user type that you'd like to view from the tabs on the left.
3) Select '<user type>s' tab from the tab on the right.
4) The list of selected users is displayed.

### Use case 9: Admin edits/updates a particular user
1) Log in as admin/admin and select the admin radio button.
2) Select the user type that you'd like to update from the tabs on the left.
3) Select '<user type>s' tab from the tab on the right.
4) Select the 'pencil' icon near the user which you'd want to edit/update.
5) Make the required changes and then click on the 'Update <user type> details' button.
6) That user is now updated.

### Use case 10: Admin deletes a particular user
1) Log in as admin/admin and select the admin radio button.
2) Select the user type that you'd like to delete from the tabs on the left.
3) Select '<user type>s' tab from the tab on the right.
4) Select the 'trash' icon near the user which you'd want to delete.
5) That user is now deleted.






