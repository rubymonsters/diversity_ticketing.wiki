* Katrin [added new fields to `Event`](https://github.com/rubymonsters/diversity_ticketing/issues/41) based on feedback from Anika. She made a [sketch of the event form](https://form.jotformeu.com/52822997388373) first, to work out how it should look.

* When we reviewed Katrin's pull request, we realised that the error messages on the event form don't appear on the preview page. We can fix this with `event.valid?` and some work in the preview view.

* We fixed [the authentication problem with `events#preview`](https://github.com/rubymonsters/diversity_ticketing/issues/81) – it was not possible for users to preview their event without seeing the HTTP basic auth dialogue.



