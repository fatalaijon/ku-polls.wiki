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

## Domain Model for Iteration 3: User and Votes

In Iteration 3 I added users (django.contrib.auth.models.User objects) and Votes.

A `Vote` is a vote **by** a User **for** a Choice.

Hence a model for `Vote` might be

```
     Vote 
--------------
user: User
choice: Choice
```

Does a `Vote` also need a reference to the `Question` that the Vote applies to?

### Design and Implementation Considerations

1. When an authenticated user visits a poll, we need to get his previous vote (if any).  Having the question as part of `Vote` makes this simple.
2. Since a `Choice` already has a reference to a Question, we can get the Question from the Choice.  For convenience, we can write a property in `Vote` like:
   ```python
   @property
   def question(self):
       return self.choice.question
   ```
   The downside of this is that the property can't be used in a `filter` as part of a Django QuerySet expression.
3. Adding `question` as an attribute to Vote is redundant (duplicates info already in Choice) and creates the possibility of inconsistency.

Decision:  I decided to *not* have a `question` attribute in Vote and write a property instead.

### Refactoring `votes` attribute in `Choice`

The templates for showing results need to know the total votes for each `Choice`.
In the old domain model, `Choice` has a `votes` (int) attribute.  This won't work in the revised domain model.

I replaced the `votes` attribute with a `votes` property that counts Vote objects that match a choice.
The templates work without any modifications!

*Important*: We do all the work using a Django query expression -- no need to create any Vote objects from the database, which is slower and could use a lot of memory.

This is the efficient way to do it:

```python
class Choice(models.Model):

    @property
    def votes(self):
        """Get the number of votes for this choice."""
        return Votes.objects.filter(.......).count()  # code elided 
```

This is inefficient. It wastes time and memory creating Vote objects from the database:
```python
class Choice(models.Model):

    @property
    def votes(self):
        """Get the number of votes for this choice."""
        # DON'T DO THIS
        count = 0
        for vote in Votes.objects.all():
            if vote.choice == self:  count += 1
        return count
```

### First Design

In the first implementation, a `Vote` contains references to a User, Choice, and Question. In Python, this looks like:

```python
class Vote(models.Model):
    """A vote by a user for one choice (answer) to a poll Question."""
    question = models.ForeignKey(Question, on_delete=models.CASCADE, null=True)
    choice = models.ForeignKey(Choice, on_delete=models.CASCADE)
    user = models.ForeignKey(
            django.contrib.auth.models.User,
            null=False,
            blank=False,
            on_delete=models.CASCADE
            )
```

and it worked.  Some views need to find a user's previous vote on a poll question.
So I defined a function:

```python
def get_vote_for_user(user, poll_question):
    """Find and return an existing vote for a user on a poll question."""
    try:
        votes = Vote.objects.filter(user=user).filter(question=poll_question)
    except Votes.DoesNotExist:
        return None
    if len(votes) == 0:
        return None
    if len(votes) > 1:
        logger = logging.getLogger(__name__)
        logger.error(f"user {user} has {len(votes)} votes for poll {poll_question.question_text}")
    return votes[0]
```

### Second Implementation

Experimenting with the Django shell, I found that we can walk the object graph in a `filter` expression to get the question associated with a Choice.

So, to get a user's previous vote on a specified question, we can search for it via the `choice` attribute.   Django filter expressions use double-underscore between an object and attribute of an object.

So, in `get_vote_for_user` we can select Votes based on user *and* question:
```python
    votes = Vote.objects.filter(user=user).filter(choice__question=poll_question)
```
(there should be at most one match.)

Hence, the `question` attribute of `Vote` isn't needed.  I deleted it.

This yields a domain model like this:

[[images/user-vote-choice.png|domain model for user-vote-choice]]
