If time/resources permit and "Later Version" issues have been addressed, these are some additional ideas to consider.

## Feature requests

### Assignment flexibility

* **Add customizable general grace period that applies to each phase of an assignment (instructor/student request)** - Allow for setting a "late" toggle for answering, comparing, and self-evaluating during which students can still submit responses, though these are marked as late. Note that the UI would need to allow students to access the step up to 24 hours late (i.e., buttons and links still visible and working), but the displayed cut-off should still be the original time.

* **Allow assignments to be restricted to particular groups (instructor/researcher request)** - Useful in situations (e.g., research) requiring a/b options; current workaround is to set up separate courses and enroll the desired proportion of students in each.

* **Allow assignments to use different groups (instructor request)** - Enables use case of instructor switching up the groups for each ComPAIR assignment; otherwise requires setting up a new course.

* **Enable duplicating assignments between courses (instructor request)** - Instructors can currently duplicate an assignment, but only within the same course. Expand this capability to duplicate assignments across different courses.

* **Give instructors and/or admins the option to select the scoring algorithm used (developer suggestion)** - Add this option on the course or assignment level, since we have multiple options now. 

* **Include further training when using practice pairs for an assignment (researchers/instructor suggestion** - Ask instructors to set feedback for comparison examples based on the student's choice for each criterion. Requires adding a new screen after a comparison example has been done to give the student the feedback.

* **Let instructors enable visibility of comparison answers for students (instructor/ISS request)** - Include the ability for instructors to choose if students see the peer answer their answer was compared with in the context of the feedback they received from that comparison.

* **Let instructors show criteria outcomes to students (instructor request)** - Enable displaying to students how they performed comparatively on 2+ criteria.

* **Provide option to include any peer feedback on the self-evaluation screen (instructor/student request)** - Help students reflect on what others wrote about their answer (when available), but needs to toggle for situations where instructors don't want students using what peers say in responses.

* **Set and enforce word count min/max for textboxes (instructor/student request)** - Let instructors specify a min/max for answers and feedback, and display and track this for students.

* **Streamline use of groups for assignments (instructor request)** - Allow easier assignment of groups especially for large classes (800+ students in existing groups of 6 is a significant time commitment to sort manually), e.g., a file upload that can assign students to groups vs. having to do each individually.

### Comparison flexibility

* **Allow file uploads in peer feedback (instructor request)** - Make feedback options as rich as answering, allowing file uploads when students give each other feedback. (Since file metadata may identify the feedback giver, possibly restrain this to feedback outside comparisons?)

* **Enable feedback from instructors/TAs on comparisons themselves (student request)** - Add a button for instructors/TAs to leave feedback from the comparisons tab for each student shown. This button could appear in the h4 divider that contains the student's name (last, first) on the right-hand side and launch a modal (same as it does on the answers tab) to write the feedback. Students could view the feedback where they can see their comparisons.

* **Set an option for limiting the number of comparisons that require feedback (instructor/researcher request)** - For use in courses that might value a more accurate ranking over learning via writing peer feedback; current workaround is to enter one character in each feedback box.

### Report flexibility

* **Add time-based reporting (instructor suggestion)** - Decide how to best calculate from the analytics: how much time a student is spending on each comparison, how much time a student is spending on all comparisons for a given assignment, how much time students are spending on average on comparisons for a given assignment, how each student compares to the average (perhaps using buckets, e.g., close to average, slightly above, slightly below, much higher, much lower), etc. Share in new report. Repeat with self-evaluations too?

* **Enable downloading of answers themselves in separate files (instructor request)** - Let instructors download answers as individual files, which can then be uploaded to plagiarism-checking service sites.

* **Let instructors download assignment outcomes from the Participation tab (developer suggestion)** - Enable instructors to download report(s) for the assignment they are viewing when in the Participation tab for that assignment. Could either be a button that opens a modal (which then generates the link to click to download similar to existing Download Reports screen) or directly downloads the report (preferable, if possible).

### System-wide improvements

* **Change status bar UI to more clearly indicate process (developer suggestion)** - Experiment with better ways to show students the overall scope and where they are in it. See [peerScholar screenshot](https://user-images.githubusercontent.com/6118592/38058619-602269e6-3298-11e8-8a6e-7fda8e6e5f8d.jpg) for one approach to this.

* **Create internal notifications system (student request)** - Start with alerting students to what we notify them over email them about, e.g., new feedback added, upcoming end date for answering, comparing, or self-evaluating.

* **Expand options for RTE (instructor request)** - Allow for more formatting options and shortcuts in the rich text editors (e.g., ctrl-K to insert hyperlink)

* **Make grading more robust (instructor request)** - Add manual entry option for grading and change how grades can be calculated. On the assignment form, change participation grade to simply grade. Allow for six options instead of three, enabling participation-based and instructor-entered for each of the three areas (answering, comparing, self-evaluating). Each of the six options gets its own weighting, totaling 100% overall. On the comparisons tab, conditionally display input fields for manually entering (percentage-based) grades related to the answer, feedback, and self-evaluation (a request was also made for this externally by UNB).

* **Switch delete confirmation to more customizable dialogue (developer suggestion)** - Enable customization of button text and focus. Ideally we repeat action in buttons vs. just yes/no and have in focus the action that is least destructive (in this case, cancel).

* **Sync groups with Canvas (instructor request)** - Syncing group from Canvas into ComPAIR would simplify group management for instructors (so they only need to create the groups once). Would introduce several coding complications and new Canvas API integration, but UBC instructors have stressed wanting this.

## Code cleanup

* **Add sentry for crash monitoring (developer suggestion)** - See [this](https://github.com/getsentry/sentry).

* **Improve automated testing of workflows (developer suggestion)** - Update existing front-end and integration tests so they are working with the current UI, add new integration tests to fully cover the common workflows (see the test plan in ServiceNow), and look into alternatives to / issues with saucelabs.

* **Make database migration run automatically (developer suggestion)** - Useful for contexts outside of our own.

* **Refactor the login and authentication (developer suggestion)** - See [this](http://thejackalofjavascript.com/architecting-a-restful-node-js-app/).

* **Replace flask restful with flask marshmallow (developer suggestion)** - Flask restful doesn't provide options for hiding certain fields based on lambda conditions for specific records in a list (e.g., emails from #618). Instead we can refactor our api serialization to use flask marshmallow which has similar features, usage, and extra features that can simplify our current serialization methods.

* **Revisit and improve how caching works (developer suggestion)** - Look into separating return data into normal (cached) data and status (not cached) endpoints.

## Support sites

* **Add interactive demo of comparative judgement and results (developer suggestion)** - Something along the lines of [this demo](https://www.nomoremarking.com/demo1).

* **Include additional assignments in demo (instructor request)** - Show a completed assignment (with scores/ranking) and a group assignment.