## **Goal**

Improve web application "KU POLLS" has more features. And make app more easy to use, clean page and working correctly.
 
## **New Features**

1. Redirect correctly URL.
2. View results without voting.
3. Interval for voting.
    * cannot vote if timeout.
4. Have new navigation between pages.
5. Improve the appearance of voting results page.

## **Tasks**

All tasks should be recorded on [Project Board for Iteration 2](https://github.com/users/inwpolol/projects/2/views/3?filterQuery=iteration%3A2)

1. Create a task board on Github for this iteration, and enter tasks.
2. Add `end_date` attribute that is the ending date for voting in the Question class.
3. Add two methods in the Question class.
    * `is_published` returns True if current date is on or after question’s publication date.
    * `can_vote returns` True if voting is allowed for this question.
4. Redirect invalid URL to index page.
    * polls that cannot vote.
    * base URL of the web site such as http://localhost:port/
5. Allow visitor to view results without voting.
6. Improve navigation between pages.
7. Improve the appearance of voting results page.
8. Add externalize configuration data.
9. Add correctly-formatted docstring comments to the models and views.