## Iteration 1 Plan

## Goal

A working web application that displays poll questions, allows a visitor to select a poll and choose a response. The application correctly counts number of "votes" for each response to every poll question and displays a summary of them for a selected poll question.

Questions and choices can be added or changed using the admin interface.

## Features and Major Work

1. Display a page showing a list of current poll questions.
2. Each poll question has a publication date (starting date) and is not shown before the starting date.
3. Each poll question is a link to a page displaying the question and a list of choices. A visitor can select a choice and press a button to submit a vote. His vote is recorded when he does this.
4. After voting, a visitor can see the total votes for each choice on a poll question.
5. Poll questions and choices are saved to a database.
6. Poll questions are created using the admin interface (no custom interface yet).

## Application Design

3. Design the UI and navigation.  We need:
   - home page (index) displays a list of poll questions with links to each question
   - question detail page displays poll question and list of choices with a way of selecting a choice
   - results page displays vote totals for a particular question, with navigation links

## Tasks

All tasks are recorded on the Project Board for Iteration 1. Most or all tasks should be converted to Issues in the `ku-polls` repo.

1. Create a task board for this iteration and enter tasks for work to be done.
2. Create a Django application with an "app" named `polls` (Tutorial part 1).
2. Create domain classes for `Question` and `Choice`. Create and migrate database (Tutorial part 2).
3. Create an admin user (also Tutorial Part 2).
4. Implement a view for home page (index) showing a list of polls. Start the view for question detail page (Tutorial part 3).
5. Implement a web form submitting a vote on a poll choice, and back-end to handle form submission and record the vote (Tutorial part 4)
6. Write Unit Tests (Tutorial part 5)
   - test that question is not displayed before starting date (`pub_date`)
   - test that question is displayed after the `pub_date`
   - test that index page displays correctly even if no poll questions available
   - test that "votes" are counted correctly - this is not in the tutorial
7. Add CSS styling (Tutorial part 6)
8. Add at least 2 interesting questions to the application. Delete the "What's up" question.


## Evaluation Criteria

1. Application passes all unit tests.
2. Application runs and displays list of current poll questions.
3. User can select a poll question, see a list of choices, select a choice, and submit his choice.  His selection is added to the "vote" count for his selected choice.
4. After user submits his choice, application shows vote totals for each answer to a question.
5. All navigation links work correctly.
6. Application has some CSS styling and text is easy to read.
7. Application has at least 2 interesting questions. No trivial questions like "What's up?", "How do you feel?".
8. All code committed to Github on `iteration1` branch and merged into `master` or `main`.

