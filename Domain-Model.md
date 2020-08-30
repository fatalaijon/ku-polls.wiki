## Domain Model for Iteration 1

* A poll question has some text, a publication date (start date), and a closing date.
  - We don't need closing date for this iteration so don't add it yet.
  - each Question has a set of Choices (is it a list or set?)
* Each choice has some text.
* Record the number of votes as part of the choice.

Looks like we need something like this:

[[images/question-choice-domain-model.png|domain model]]

The `id` attribute is automatically created by Django, and assigned when an object is saved.
It does not need to declared in the models classes.