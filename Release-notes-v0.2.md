3 September 2018

MaM is a hiring platform, attempting to supplant the resume with something that better-represents the candidate using dynamic, verifiable information. If they're successful, Mark and Maven's profiles will help to solve the pervasive issues in diversity, gender imbalance, and talent underavailability by improving the accuracy at which candidates are priced.

0.2 Release Notes
Applications are still very manual, but I added a field to the Google sheet for tracking applicants that indicates application status, because we rejected our first applicant last week (milestones!). I also improved the data processing programme to essentially "better fuck around with the data." Let's call that programme the "Mark and Maven profile creator." What I wanted it to be able to do (for now) is read a buttload of output data from a persons' HAT and turn it into "things you can now know about that person." Which now it does, exporting each into a new .csv. 

0.2 Features list
- An admin can download a locations dataset and have a clearly-defined library of data assets that it can use from that set, including:
-- A random location they were at
-- A random day's worth of locations
-- Their most commonly-recorded location
-- Their most commonly-recorded location between midnight-5am
-- Every location recorded between midnight-5am
-- Their most commonly-recorded location between 9am-5pm
-- Every location recorded between 9am-5pm
-- Most recent location recorded
- An admin can see application status as a part of the active user database

ROADMAP 

0.3 Planned Features
- A candidate can create a MaM profile (ie, it is technically possible)

Icebox:
- Candidates are stored in a cloud-based systems with backup and automated comms. Like Mailchimp!
- An admin can run a program that will handle first-touch communications automatically, so that all they have to do for every application is add the name and email address to the live applicants roster
- An admin can run a program that handles client-facing communications automatically, including daily and weekly applicant updates (Admin can manually handle application downloads and folder uploads etc but doesn't have to create and send emails, they just have to set up the contact as a new client and press go)
- MaM have a better (branded) word for "Mark and Maven profile" that can be used as an alternative to resume