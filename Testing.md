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

**Steps**: Login in to the account of a user. On the left, select the option to 'Contact a Teacher', 'Contact a Volunteer' or 'Contact a Donor' as applicable by user-type. You will find a list of available recipients to whom you can send a message. Messages sent and received are then available in the 'Sent messages' and 'Received messages' tabs of the respective user's account home.

2) A user searches for list of domain objects that match a criteria:
On the application landing page (without logging in), you can search for projects available from our third-party API provider: Donorschoose.org.

3) A user views all domain objects related to the user: 
* A teacher can view/create Projects and send/receive messages from his/her account.
* A Volunteer can view all the pending/approved projects and send/receive messages from his/her account.
* A Donor can view all the approved projects and send/receive messages from his/her account.

