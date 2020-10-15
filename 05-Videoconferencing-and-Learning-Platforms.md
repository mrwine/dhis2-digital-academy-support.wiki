# Creating a new course

So far, this step is done by the DHIS2 Digital Learning Support Team.

## Course set up on OpenedX (if using OpenedX)

Once the course is set up, please check that in **Settings** > **Advanced settings**

* `Invitation Only` is set as `true` as the participants will be pre-selected then enrolled by invitation.
* the `Course Visibility In Catalog` is set as `None` ? Else any user can see the course in the catalogue, while the `about` page has not yet been customized

> **Note:**
> When the `about` page is customized and the `invitation only` still set as `true` you can set the `Course Visibility In Catalog` back to Both to promote the fact that you are about to run digitalised academy.

## LTI integration (for course support) on OpenedX
(Zoom accessible from the learning platform, which means that participants do not have to use multiple platforms)

So far, the LTI integration is set up by the DHIS2 Digital Learning Support Team. In this case, you can go directly to the second section "Setting up Zoom" further down.

If it has been agreed that you are in charge of the integration, here are the main steps:

* Make sure you are logged into Studio
* Select unit you want LTI displayed
* Add new component via advanced LTI Consumer - if the LTI Consumer is not available, please add it via the "advanced settings" 

### Activating LTI for your course

* In "advanced settings" - "Advanced module" list add `"lti_consumer"` in the brackets (with "")

* "In advanced settings" - "LTI Passports" add `<"zoom:LTI key>:<LTI secret">`
LTI key and LTI secret can be found in the https://applications.zoom.us/home/lti/rich/credential, LTI credentials. 
* Edit the session. In the custom paramenters, add this in the brackets:   
if you need to change intructor email, add the domain to "Approved Domains" in https://applications.zoom.us/home/lti/rich/credential 

## Setting up Zoom

### Facilitators' team profile set up on Zoom

Differences between the different roles: https://support.zoom.us/hc/en-us/articles/360040324512-Roles-in-a-meeting a. Who is the main host b. Who are the co-hosts c. Will you need any participants to share their screen at some point? If yes, then the easier way is to temporarily set up this participant as a co-host 

Only the host can: a. Assign participants to breakout rooms b. Can organise polls c. End meeting d. Promote participant to host or co-host e. Live stream on social media (if accounts allow)

Assign a host or moderator for each sessions to moderate any chat functionalities of your video platform, assist in Q&A, and provide back up and technical support for speakers and attendees.

### Links to videoconferencing
Make sure video or webinar links to each session are readily accessible so no one needs to search frantically during the event. The link should remain the same for the entire Academy.

### Checking the sharing screen function
a) Is the host able to share his screen? 
b) Are all the co-hosts able to share their screens?

### Break-out rooms
Will you need break-out rooms? 
a) Do you have the participants list per break-out room?

### Internet connection
Using a wire connection when hosting or presenting during an Academy as the connection is more stable and a better bandwidth.

### Zoom set up
- Waiting room is enabled
- Participants cannot unmute themselves

- Chat discussion. several options: a) Disabled so that you will not be disturbed during your session or b) Enabled but participants can send message only to the host or c)Enabled and participants can send messages that all the attendees and facilitators can see and reply to.

### Recording
- The Digital Learning Development team member should be assigned to your session and will be in charge of organising the recordings.
- Microphone check-up
- Are the host and co-hosts microphones working well?
- Using headset

### Other details
- No background noise
- Being isolated in a room

Full guidelines on Zoom available on: https://docs.google.com/document/d/1d-BbgvAj5zOnLfWR2d_9_qyxMf2sseOIcXmkHDSR0hU/edit?usp=sharing

## The Learning Platform: OpenedX or Moodle

So far, the configuration is done by the DHIS2 Digital Learning Support Team.



Please make sure you double check the below:

- Beginning and ending date of the course is set - up
- Time set up for the course to be visible for participants
- Access to the course on registration
- Participants are pre-registered manually on the Learning Platform: email addresses to be included
- Send a registration message to the participants with the link of the course. - Those needing to create an account would need to create one
- Participants would need to know what time to connect on the Learning Platform
- UiO gave you access to DHIS2 YouTube channel to upload all the videos
 - Exercices in downloadable format ready