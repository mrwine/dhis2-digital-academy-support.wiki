# Enrolling participants

The digitalised course restricts enrollment to invitation by the course staff. This implies that the course staff needs to invite participants to enrol.

The registration procedure is done on the **Membership** tab of the **Instructor** Dashboard of the course.



![Batch Enrollment](https://github.com/mrwine/dhis2-digital-academy-support/blob/master/assets/images/batch-enrollment.png)

Below, we describe 2 ways to enroll and notify participants.

## Default Procedure (english only)

The fastest and simplest is to:

1. List the participants in the **Batch Enrollment** section
1. Make sure to tick both **Auto Enroll** and **Notify user by email** checkboxes
1. Click the **Enroll** button

![with notification](https://github.com/mrwine/dhis2-digital-academy-support/blob/master/assets/images/batch-enrollment-with-invitation.png)

If the enrollment is successful and the invited participant already has an account on academy.dhis2.org, her email address will be listed under the section **Successfully enrolled and sent email to the following users:** and the following email (not editable for now) will be sent:

```email
Subject: You have been enrolled in {course name}

Dear %%USER_FULLNAME%%,

you have been enrolled in {course name} at academy.dhis2.org by a member of the course staff.  
The course should now appear on your academy.dhis2.org dashboard.

To start accessing course materials, please visit  
https://academy.dhis2.org/courses/course-v1:{organization}+{course number}+{course run}/

----  
This email was automatically sent from academy.dhis2.org to %%USER_FULLNAME%%
```

If the invited participant doesn't have an account yet, she will be listed under **Successfully sent enrollment emails to the following users. They will be enrolled once they register:**

```email
Subject: You have been invited to register for {course name}

Dear student,

You have been invited to join {course name} at academy.dhis2.org by a member of the course staff.

To finish your registration, please visit https://academy.dhis2.org/register and fill out the  
registration form making sure to use {user email} in the E-mail field. To start accessing course  
materials, please visit  
https://academy.dhis2.org/courses/course-v1:{organization}+{course number}+{course run}/

----  
This email was automatically sent from academy.dhis2.org to {user email}
```

## Alternative Procedure

You may want to either send another text, or send an html mail or even send a mail in another language. The following procedure will guide you through.

1. List the participants in the **Batch Enrollment** section
1. Make sure to tick both **Auto Enroll** checkbox
1. Make sure to untick **Notify user by email** checkbox
1. Click the **Enroll** button

> Important: may you forget to untick the **Notify user by email** checkbox, the default email will be sent to the invited participant

![with notification](https://github.com/mrwine/dhis2-digital-academy-support/blob/master/assets/images/batch-enrollment-no-invitation.png)

If the enrollment is successful and the invited participant already has an account on academy.dhis2.org, her email address will be listed under the section **Successfully enrolled the following users:** and if she doesn't have an account yet, she will be listed under **These users will be enrolled once they register:**

You can then copy/paste the lists to use them with an application such as MailChimp.
