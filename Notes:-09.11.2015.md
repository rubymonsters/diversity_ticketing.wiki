* Katrin [added new fields to `Event`](https://github.com/rubymonsters/diversity_ticketing/issues/41) based on feedback from Anika. She made a [sketch of the event form](https://form.jotformeu.com/52822997388373) first, to work out how it should look. [Her notes are on Google Docs](https://docs.google.com/document/d/1zhvUpI0Z_RBD3PYmJ6rJblf3WwO2on4X6eGJDdMzzYc/edit).

* When we reviewed Katrin's pull request, we realised that the error messages on the event form don't appear on the preview page. We can fix this with `event.valid?` and some work in the preview view. [(issue #85)](https://github.com/rubymonsters/diversity_ticketing/issues/85)

* We fixed [the authentication problem with `events#preview` and `applications#create`](https://github.com/rubymonsters/diversity_ticketing/pull/87) – it was not possible for users to preview their event without seeing the HTTP basic auth dialogue.


