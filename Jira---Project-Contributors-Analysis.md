**Author**: Devin Sit

# Goal

This report will look at analyzing the various types of data found in Jira in order to determine an approach that will allow us to accurately classify whether or not a person was an *actual* contributor to a particular project.

The reason we want to determine *actual* contributors (as opposed to just taking everyone who was ever assigned to any of a project's tickets) is, at least, two-fold:

* To derive more accurate value for the end user, and
* To combat the noisy-data problem of users potentially creating tickets for a lot of different projects, but not having actually *worked* on them.

As such, the outcome of this analysis should be a model of some sort that can take in some amalgamation of a user's Jira data for a particular project, and then give a yes/no answer to whether or not they actually contributed to that project. 

This model might be purely heuristic based, or it might end up needing to be machine learning based -- the analysis will determine which type of model is more fit for the task.

# Initial Methodology

This analysis will attempt to look at the data found in both the off-network Jira instance that the CDH Studio leverages (i.e. [jira.ised-isde.canada.ca](https://jira.ised-isde.canada.ca))) and the in-network Jira instance for all of Innovation Canada (i.e. [jira.ic.gc.ca](https://jira.ic.gc.ca)). 

Due to the constraint of having to be in-network to access the Innovation Canada Jira instance, the off-network Jira instance will be more primarily leveraged.

From the Jira instance(s), issue, user, and project data can be pulled back using the exposed REST APIs. This will enable us to get information on who was assigned to which tickets, how much time they logged, the number of tickets they were assigned to, the number of people who were assigned to tickets in a project, etc.

From here, once we have a collection of information, it will be a process of cleaning and cutting the data to see if we can derive any correlations between certain features and whether or not a user actually contributed to the project.

# Hypotheses

As with any statistical analysis, we have a number of different hypotheses that we want to test to determine if the data is how we think it is. Once we have established these hypotheses, it will then be a process of analyzing the data to determine whether or not it rejects the hypotheses.

## Assumption: Time logged is a proxy for project contribution

Since we won't actually have the information of who contributed to which project (short of sending out a questionnaire to a couple of hundred people), we will have to use a feature a proxy that outcome. We have decided, from a purely intuitive and logical standpoint, that **time logged** would be a decent proxy feature for this use case. This is because it can be reasoned that if a user was actually going to log any time for a ticket, it would really only make sense that they would do so *if they worked on the ticket*. Following from this, it would then make sense that the user could be said to have *contributed to the project*.

Obviously, if the data doesn't support this, then we'll have to rework some things. And the only way to *really* find out if this hypothesis can be rejected or not would be to send out that questionnaire asking people if they actually did/did not contribute to this or that project.

All the following hypothesis which reference **time logged** will thus really be referencing **contributed to the project**.

## 1. Total number of tickets is correlated to time logged

That is, the more total time logged by a person for a certain project, the higher the number of any type of ticket they are assigned to (for that project).

## 2. Number of 'Done' tickets is correlated to time logged

That is, the more total time logged by a person for a certain project, the higher the number of 'Done' tickets they have (for that project).

## 3. Number of 'In Progress' tickets is correlated to time logged

That is, the number of tickets where the user was the assignee while the ticket was 'In Progress' goes up as time logged goes up.

## 4. Number of 'Todo' tickets is correlated to time logged

That is, the total number of 'Todo' ticket's a person is assigned to goes up as the amount of time they have logged so far for a certain project goes up.

## 5. Number of creator tickets is correlated to time logged

That is, as the number of tickets where a user is the creator goes up, so too does the amount of time they've logged.

## 6. Number of story tickets is correlated to time logged

## 7. Number of bug tickets is correlated to time logged

## 8. Number of high priority tickets is correlated to time logged

That is, the number of high priority tickets that a user is assigned to for a certain project goes up as the amount of time the user logs goes up.

## 9. Number of comments is correlated to time logged

That is, the more total time logged by a person for a certain project, the more the comments the person would have left on tickets for that project.

## 10. Number of changelog items is correlated to time logged

That is, the total number of changelog items across all tickets for a person for a given project goes up as the amount of time logged for that person for that project goes up.

## 11. Number of status change changelog items is correlated to time logged

# Other Hypotheses

## a. There is no difference between the reporter and the creator of a ticket

That is, there is a very strong correlation between who created a ticket and who is marked as the ticket's reporter.

## b. Priority is not a used ticket field.

That is, everyone just leaves the priority at the default setting.