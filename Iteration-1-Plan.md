## Iteration 1 Plan

**Goal**: a working web app that displays poll questions, allows a visitor to select a poll question and choose a response. Application correctly counts number of "votes" for each response and displays a summary of them for a selected poll question.

## Tasks

1. Create a task board on Github for this iteration.
2. Create a polls application with `Question` and `Choice` model classes (Tutorial part 2).
3. Design the UI and navigation.  We need:
   - home page (index) displays a list of poll questions with links to each question
   - view question detail page displays poll question and list of choices with a way of selecting a choice
   - view results page displays vote totals for a particular question, has navigation links
4. Implement the view for home page and start of question detail page (Tutorial part 3)
5. Implement a form for question detail page, and backend to handle the form and record a vote (Tutorial part 4)
6. Write Unit Tests.
   - test that question is not displayed before starting date (`pub_date`)
   - test that question is displayed after the `pub_date`
   - test that index page displays correctly even if no poll questions available
   - test that "votes" are counted correctly - this is not in the tutorial
7. Add CSS styling (Tutorial part 6)
8. Add at least 2 interesting questions to application.
   - Delete "what's up" question.

## Evaluation Criteria

1. Application runs, displays list of current poll questions, allows voting on a question, shows voting results for a question.
2. Application passes all unit tests.
3. Application has some CSS styling.
4. Application has at least 2 interesting questions. No dumb questions like "What's up?", "How do you feel?".
5. All code committed to Github on iteration1 branch and merged into `master`.
