If time/resources permit, these are some ideas to consider and pull from.

## Feature requests
* **Allow assignments to be restricted to particular groups** - Useful in situations (e.g., research) requiring a/b options; current workaround is to set up separate courses
* **Set an option for assignments limiting the number of comparisons that require feedback** - For use in courses that might value a more accurate ranking over learning via writing peer feedback; current workaround is to enter one character in each feedback box.
* **Add customizable general grace period that applies to each phase of an assignment** - Allow for adding a "late" timeframe for answering, comparing, and self-evaluating during which students can still submit responses though these are marked as late. Note that the UI would need to allow students to access the step up until this later time (i.e., buttons and links still visible and working) but the displayed cut-off should probably still be the original time.
* **Create internal notifications system** - Start with alerting students to what we email them about, e.g., new feedback added, upcoming end date for answering, comparing, or self-evaluating.
* **Enable feedback from instructors/TAs on comparisons themselves** - Add a button for instructors/TAs to leave feedback from the comparisons tab for each student shown. This button could appear in the h4 divider that contains the student's name (last, first) on the right-hand side and launch a modal (same as it does on the answers tab) to write the feedback.


## UX/UI improvements
* **Let instructors download assignment outcomes from the Participation tab** - Enable instructors to download report(s) for the assignment they are viewing when in the Participation tab for that assignment. Could either be a button that opens a modal (which then generates the link to click to download similar to existing Download Reports screen) or directly downloads the report (preferable, if possible).
* **Change status bar UI to more clearly indicate process** - Experiment with better ways to show students the overall scope and where they are in it. See [peerScholar screenshot](https://user-images.githubusercontent.com/6118592/38058619-602269e6-3298-11e8-8a6e-7fda8e6e5f8d.jpg) for one approach to this.


## Code cleanup
* **Replace flask restful with flask marshmallow** - Flask restful doesn't provide options for hiding certain fields based on lambda conditions for specific records in a list (e.g., emails from #618). Instead we can refactor our api serialization to use flask marshmallow which has similar features, usage, and extra features that can simplify our current serialization methods
* **Improve automated testing of workflows** - Update existing front-end and integration tests so they are working with the current UI, add new integration tests to fully cover the common workflows (see the test plan in ServiceNow), and look into alternatives to / issues with saucelabs.
* **Make database migration run automatically** - Useful for contexts outside of our own.
