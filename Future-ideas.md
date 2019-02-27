If time/resources permit and "Later Version" issues have been addressed, these are some additional ideas to consider.

## Feature requests

* **Add customizable general grace period that applies to each phase of an assignment** - Allow for setting a "late" timeframe for answering, comparing, and self-evaluating during which students can still submit responses though these are marked as late. Note that the UI would need to allow students to access the step up until this later time (i.e., buttons and links still visible and working) but the displayed cut-off should probably still be the original time.

* **Allow assignments to be restricted to particular groups** - Useful in situations (e.g., research) requiring a/b options; current workaround is to set up separate courses.

* **Allow richer text/media in peer feedback** - Make feedback options as rich as answering, allowing for more customization and file uploads. (Since file metadata may identify the feedback giver, possibly restrain this to feedback outside comparisons?)

* **Expand options for RTE** - Allow for more formatting options and shortcuts (e.g., ctrl-K to insert hyperlink)

* **Create internal notifications system** - Start with alerting students to what we email them about, e.g., new feedback added, upcoming end date for answering, comparing, or self-evaluating.

* **Enable feedback from instructors/TAs on comparisons themselves** - Add a button for instructors/TAs to leave feedback from the comparisons tab for each student shown. This button could appear in the h4 divider that contains the student's name (last, first) on the right-hand side and launch a modal (same as it does on the answers tab) to write the feedback.

* **Give instructors and/or admins the option to select the scoring algorithm used** - Add this option on the course or assignment level, since we have multiple options now. 

* **Make grading more robust** - Add manual entry option for grading and change how grades can be calculated. On the assignment form, change participation grade to simply grade. Allow for six options instead of three, enabling participation-based and instructor-entered for each of the three areas (answering, comparing, self-evaluating). Each of the six options gets its own weighting, totaling 100% overall. On the comparisons tab, conditionally display input fields for manually entering (percentage-based) grades related to the answer, feedback, and self-evaluation (a request was also made for this externally by UNB).

* **Set an option for assignments limiting the number of comparisons that require feedback** - For use in courses that might value a more accurate ranking over learning via writing peer feedback; current workaround is to enter one character in each feedback box.

* **Group sync with Canvas** - Syncing group from Canvas into ComPAIR would simplify group manage for instructors (so they only need to create the groups once). Would introduce several coding complications and new Canvas API integration, but UBC instructors stress wanting this.

* **Allow copying assignments between courses** - Instructors can currently duplicate an assignment, but only within the same course. Expand this capability to duplicate assignments across different courses.

## UX/UI improvements

* **Change status bar UI to more clearly indicate process** - Experiment with better ways to show students the overall scope and where they are in it. See [peerScholar screenshot](https://user-images.githubusercontent.com/6118592/38058619-602269e6-3298-11e8-8a6e-7fda8e6e5f8d.jpg) for one approach to this.

* **Let instructors download assignment outcomes from the Participation tab** - Enable instructors to download report(s) for the assignment they are viewing when in the Participation tab for that assignment. Could either be a button that opens a modal (which then generates the link to click to download similar to existing Download Reports screen) or directly downloads the report (preferable, if possible).

* **Switch delete confirmation to more customizable dialogue** - Enable customization of button text and focus. Ideally we repeat action in buttons vs. just yes/no and have in focus the action that is least destructive (in this case, cancel).

## Code cleanup

* **Add sentry for crash monitoring** - See [this](https://github.com/getsentry/sentry).

* **Improve automated testing of workflows** - Update existing front-end and integration tests so they are working with the current UI, add new integration tests to fully cover the common workflows (see the test plan in ServiceNow), and look into alternatives to / issues with saucelabs.

* **Make database migration run automatically** - Useful for contexts outside of our own.

* **Refactor the login and authentication** - See [this](http://thejackalofjavascript.com/architecting-a-restful-node-js-app/).

* **Replace flask restful with flask marshmallow** - Flask restful doesn't provide options for hiding certain fields based on lambda conditions for specific records in a list (e.g., emails from #618). Instead we can refactor our api serialization to use flask marshmallow which has similar features, usage, and extra features that can simplify our current serialization methods.

* **Revisit and improve how caching works** - Look into separating return data into normal (cached) data and status (not cached) endpoints.

## Support sites

* **Add interactive demo of comparative judgement and results** - Something along the lines of [this demo](https://www.nomoremarking.com/demo1).

* **Include additional assignments in demo** - Show a completed assignment (with scores/ranking) and a group assignment.