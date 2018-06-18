## Description

'crowdfundClassroom' is a project aimed at creating a platform to raise funds for public schools through crowdfunding. Teachers from public schools can identify the critical resources that they need and can create a project to raise funds for the same. A school can have multiple projects raised by a teacher. The teacher-led project can also be for Professional development, which would enable the teacher to serve his/her students better. Interested individuals, including teachers, can choose to volunteer for the platform. Volunteers assist in the smooth functioning of this platform. They are experienced and trained individuals who review every project request before posting it on the online platform. They are the point of contact for teachers and donors and represent the platform. They can contact and be contacted by teachers and donors through messaging.

Donors can view projects and can choose the one they wish to donate for. Every project listing shows the number of donors who have donated to that project so far and amount of money still to be raised for that project. Donors can donate to multiple projects.

The potential domain objects for this platform are school, project, and donation. The different users possible are the teacher, volunteer, and donor. 

Goals that each user can accomplish:
A teacher can create a project, become a volunteer and send messages to volunteers.
A volunteer can create a project, approve a project and send messages to teachers and donors.
A donor can view projects, donate funds for a project and send messages to volunteers.

Relations between users:
Teachers: 
Teachers can send requests to Volunteers to approve their project. Teachers can send message a volunteer.

Volunteers:
Volunteers can approve requests of teachers for their project. They can also request donors to make a donation.

Donors:
Donors can message volunteers to inquire about ongoing/active projects.

Relation of users with domain objects:
Many teachers can teach in a school. A teacher can create many projects.
Volunteers can approve many projects. They can also request for donations.
Donors can view projects. They can make donations to multiple projects.

Relation between domain objects:
A school can initiate multiple projects. Also, these projects fetch school the money requried.
Many projects can be a part of the same school. Each project can have multiple donations. These projects fund the school.
A donation is required for projects. Multiple donations can be made for a single project.                     

Third Party API:
The API is made available by [DonorsChoose.org](https://data.donorschoose.org/docs/overview/). It will be used to find schools with active projects using zip code/school name/location. It can also be used to search active projects at a specific school or based on location.