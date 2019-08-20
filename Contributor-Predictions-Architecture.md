![SkillhubPredictionsArchitecture.png](https://github.com/CDH-Studio/skillhub/blob/master/Wiki%20Images/SkillhubPredictionsArchitecture.png)

There's a lot to unpack here. Here's a high level view of where the workflow is at right now:

* Calling the scraper\` scrapes users/projects from Jira, sends those over to the Backend, which then persists them in the database.
* Then the scraper takes the list of projects it scraped, and concurrently scrapes all of the issues from each project.
* Each project's issues then get sent to the Backend (one request per project, so that we don't break everything).
* The Backend then takes the issues and sends them over to the Predictions service which does some heavy-duty data manipulation to put the issues into a form that the ML model can understand.
* The Predictions service then feeds the processed Jira issues into the ML model, which spits out predictions for each project/person pair for whether or not they are a contributor.
* The Predictions service then returns these predictions to the Backend, which uses the predictions to create projectProfiles for all of the people that were predicted to be contributors.
* Finally, the Backend and Scraper tally up how many user/projects/contributors were scraped, and how many new ones were actually created, so that we can keep track of the scraping process as time goes on.