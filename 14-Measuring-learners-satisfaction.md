# Measuring learners' satisfaction

You can include feedback forms to gather learners' satisfaction. This is a vast topic. We want here to start with giving you some hints based on our experience as well as the tools that are currently available in the DHIS2 Acadmey toolboxes.

## Feedback at the end of a session

Gathering feedback from learners is not an easy task. To increase the both the number of feedbacks and the quality, here are a few tips:

* **integrate** feedback as part of the session and to allocate a few minutes to it;
* stress that the responses and comments are **anonymous**;
* stress that the responses and comments have **no repercution** either on the grade or on the certificate delivery;
* highlight that this is the **best way** for the facilitators to know if a session needs to be redone.

### When the course runs in academy.dhis2.org (open edX)

|Item|Poll Tool|Survey|Embedded external tools|
|---|---|---|---|
|**Type of question**|1 question|multiple questions|1 to many questions|
|**Type of options**|Multiple choice|Multiple choice grid|Multiple choice, multiple choice grid,linear scale|
|**Options format**|styled text, images|limited styled text|styled text|
|**Results**|Real time, in the course for course staff members and optionally for participants, can be exported as csv|Real time, in the course for course staff members and optionally for participants|Results can be exported as csv|
|**Anonymous**|Yes|Yes|Yes|
|**Comment field**|No, but a comment field (iframe) can be added in an extra component|No, but a comment field (iframe) can be added in an extra component|Yes|

#### Polls

You can include polls in your course to gather learners' feedback through one question and multiple possible answers Learners' poll screen example. You can notice below that images can be added as part of the options.

![Learners' poll screen example](https://github.com/mrwine/dhis2-digital-academy-support/blob/5ab5853ce2d4304d58df9214a10abeeb760b487d/assets/images/polls-student-screen.png)

As a course staff members' you can view results of the poll inside the course.

![Course staff members' poll screen results](https://github.com/mrwine/dhis2-digital-academy-support/blob/5ab5853ce2d4304d58df9214a10abeeb760b487d/assets/images/polls-staff-results-screen.png)

If the poll is configured to display the results, the learners can see them after submitting their answers.

We suggest that you follow the steps to [add a Poll in edX Studio](https://edx.readthedocs.io/projects/open-edx-building-and-running-a-course/en/open-release-hawthorn.master/exercises_tools/poll_question.html#add-a-poll-in-edx-studio) described in the official documentation.

#### Survey

If you want to gather learners' feedback through more than one questions, you may want to consider using the Survery Tool. It allows you, in a multiple choice grid format, to ask several questions with the same multiple possible answers for all the questions.

![Learners' survey screen example](https://github.com/mrwine/dhis2-digital-academy-support/blob/fe995aec48ec7e32a1af06fe8a5190cca4a101fa/assets/images/survey-student-screen.png)

As a course staff members' you can view results of the poll inside the course.

![Course staff members' survey screen results](https://github.com/mrwine/dhis2-digital-academy-support/blob/fe995aec48ec7e32a1af06fe8a5190cca4a101fa/assets/images/survey-staff-results-screen.png)

If the poll is configured to display the results, the learners can see them after submitting their answers.

We suggest that you follow the steps to [add a Survey in edX Studio](https://edx.readthedocs.io/projects/open-edx-building-and-running-a-course/en/open-release-hawthorn.master/exercises_tools/survey.html#add-a-survey-in-edx-studio) described in the official documentation.

#### Google Forms

You can as well embed Google Forms using iframes. This is be useful especially when you want to allow learners to leave comments.

Example of a poll

![Google poll student screen](https://github.com/mrwine/dhis2-digital-academy-support/blob/ef31e154452f509e32b5a2e2f27430e2ddd21957/assets/images/google-poll-student-screen.png)

Example of a survey

![Google survey student screen](https://github.com/mrwine/dhis2-digital-academy-support/blob/ef31e154452f509e32b5a2e2f27430e2ddd21957/assets/images/google-poll-student-screen.png)

Example of a linear chart

![Google linear chart screen](https://github.com/mrwine/dhis2-digital-academy-support/blob/ef31e154452f509e32b5a2e2f27430e2ddd21957/assets/images/google-linear-chart-student-screen.png)

The course staff members can access the results on a dedicated custom page. To do so, you can use **Google Data Studio** linked to the **Google sheet** generated for the form as a data source and embed it on a **custom page set** to display to staff only. You can make this page available for students as well.

![Custom page with Google Data Studio](https://github.com/mrwine/dhis2-digital-academy-support/blob/ef31e154452f509e32b5a2e2f27430e2ddd21957/assets/images/google-feedback-custom-page.png)

### When the course runs in training.dhis2.org (Moodle)

#### Built-in tools

Built-in tools will be added.

#### Google forms

You can embed Google Forms using iframes. Please refer to the Google Forms part above

## Sources

1. Poll Tool: [https://edx.readthedocs.io/projects/open-edx-building-and-running-a-course/en/open-release-hawthorn.master/exercises_tools/poll_question.html#poll-tool](https://edx.readthedocs.io/projects/open-edx-building-and-running-a-course/en/open-release-hawthorn.master/exercises_tools/poll_question.html#poll-tool)
1. Survey Tool: [https://edx.readthedocs.io/projects/open-edx-building-and-running-a-course/en/open-release-hawthorn.master/exercises_tools/survey.html](https://edx.readthedocs.io/projects/open-edx-building-and-running-a-course/en/open-release-hawthorn.master/exercises_tools/survey.html)
1. Using Google Forms with Open edX [How to conduct a student feedback survey in Open edX](https://discuss.openedx.org/t/how-to-conduct-a-student-feedback-survey-in-open-edx/3015/3)
