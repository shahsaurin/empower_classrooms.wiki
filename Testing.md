The application has 4 types of users: Teacher, Volunteer, Donor, and Admin.

The following types of users have already been created with the username/password pairs as follows:
1) Teacher: alice/alice
2) Volunteer: bob/bob
3) Donor: charlie/charlie

Following are the domain objects in this project:
1) Schools
2) Projects
3) Messages

Testing Functional requirements:
1) User to user Relation: 
This relationship is implemented in the form of messaging capability. The following pairs can send and receive messages from each other: Teacher<-->Volunteer, Donor<-->Volunteer.

**Steps**: Login into the account of a user using the credentials mentioned above (or you may register yourself as a new user). On the left, select the option to 'Contact a Teacher', 'Contact a Volunteer' or 'Contact a Donor' as applicable by user-type. You will find a list of available recipients to whom you can send a message. Messages sent and received are then available in the 'Sent messages' and 'Received messages' tabs of the respective user's account home.

2) A user searches for a list of domain objects that match a criteria:
On the application landing page (without logging in), you can search for projects available from our third-party API provider: Donorschoose.org. Enter a search query that can be based on city, project name, topic etc. and click on the search icon. A list of projects is displayed.

3) A user views all domain objects related to the user: 
* A teacher can view/create Projects and send/receive messages from his/her account:
A teacher (who belongs to a school already existing in the database) can log in into his/her account and start a new project for the school they are a part of by clicking on 'Start New Project'. The projects they create can be viewed as a list in their account dashboard by clicking 'View Created Projects'. A teacher can also send and receive messages and view the received and sent messages.

* A Volunteer can view all the pending/approved projects and send/receive messages from his/her account:
A volunteer can see all the pending projects that need approval in the list of 'Pending Projects'. After he/she approves them, they appear in the list of 'Approved projects'.
* A Donor can view all the approved projects and send/receive messages from his/her account.

4) A user views all other users related to the user:
Each user can see other users when they wish to send messages.
Teacher: Can see volunteers
Volunteer: Can see teachers and donors both.
Donor: Can see volunteers.

5) A user related to a domain object:
A teacher belongs to a school.
A teacher creates a project.
A volunteer approves a project.
A donor funds a project.
Teacher/volunteers/donors can view/send/receive messages.

6) A domain object related to another domain object:
A school can have many projects.

7) An 'admin' user can CRUD any type of user and domain object.
