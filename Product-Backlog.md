# By Epic

## Authentication

* As a user, I want to be able to create an account.
  * Acceptance Criteria:
    * I can click on a button on the landing page to take me to a form.
    * I can also navigate to a particular URL to go to the form.
    * In the form, I can enter my email and a password. Submitting the form causes my account to be created.
    * If an account with my email already exists, I am shown an error.
    * When I successfully create my account, I am logged into the application and presented with the app.
  * Technical Tasks:
    * Create the layout for the SignUp scene.
    * Link the buttons on the Landing scene to the SignUp scene.
    * Connect the SignUp scene to call the sign up API of the backend and store the authentication token locally.
    * Make the SignUp scene redirect the user to the auth'd app.\
* As a user, I want to be able to login to my account.
  * Acceptance Criteria:
    * I can click on a button on the landing page to take me to a form.
    * I can also navigate to a particular URL to go to the form.
    * In the form, I can enter my email and password. Submitting the form causes me to be logged into my account.
    * If my password or email address was wrong, I am shown an error indicating as much.
    * When I successfully log in to my account, I am presented with the app.
  * Technical Tasks:
    * Create the layout for the Login scene.
    * Link the button on the Landing scene to the Login scene.
    * Connect the Login scene to call the login API of the backend and store the authentication token locally.
    * Make the Login scene redirect the user to the auth'd app.\
* As a user, I want to be able to logout from my account.
  * Acceptance Criteria:
    * When I'm logged in, I can click on a button to log me out.
    * Once I've been logged out, I am returned to the landing page.
  * Technical Tasks:
    * Create the basic layout for the Header component with the overflow dropdown that has the 'Logout' option.
    * Make the 'Logout' option log the user out (i.e. clear their local auth token) and redirect the user to the Landing scene.

## Profile

* As a user, I want to see my profile when I login.
  * Acceptance Criteria:
    * Once I've logged into the app, I am presented with a page that has my profile information.
    * I can click on the app's logo to return me to my profile.
    * I can also click on a navigation item to return me to my profile.
  * Technical Tasks:
    * TBD\
* As a user, I want to be able to view my personal details (name, role, contact info) on my profile.
  * Acceptance Criteria:
    * I can see my name, role, various contact methods (email, phone number, etc) on my profile.
    * I can see an avatar with my initials in it on my profile.
    * My default avatar's color is picked randomly from a predefined list of assorted, pleasing colors.
  * Technical Tasks:
    * TBD\
* As a user, I want to be able to edit my personal details (name, role, contact info) on my profile.
  * Acceptance Criteria:
    * I can click a button to start editing my personal details.
    * I can modify the content of my personal details after clicking this button.
    * I can then save the updated content of my personal details after I'm done editing them.
    * If I leave any of the personal details empty, I am prevented from saving those details.
    * I am notified when my edits have been successfully saved.
    * I am notified when my edits have failed to have been saved.\
* As a user, I want to be able to view my skills on my profile.
  * Acceptance Criteria:
    * On my profile, I can see which skills I currently posses.
    * I can see that the skills are sorted in alphabetical order.
    * I can see that I have marked some skills as being 'highly proficient'.
  * Technical Tasks:
    * TBD\
* As a user, I want to be able to manually add skills that I have so that I can account for those that didn't get automatically picked up.
  * Acceptance Criteria:
    * I can click a button to bring up an interface to allow me to add a new skill to my profile.
    * In this interface, I can enter the name of the skill that I want to add.
    * I can then confirm that I want to add this skill, where it is then added to my list of skills.
    * I can also cancel adding any skills to my profile.
    * I can't add a skill that I already have (and capitalization doesn't matter for this purpose).
    * I can't add a skill with a blank name.
    * I am notified when my changes to my skills are successfully saved.
    * I am notified when my changes to my skills failed to be saved.\
* As a user, I want to be able to remove skills from my profile.
  * Acceptance Criteria:
    * I can click a button to bring up an interface to allow me to remove skills from my profile.
    * In this interface, I can remove one or more skills from my profile.
    * I can then confirm that I want to remove these skills. Once confirmed, the skills are removed from my profile.
    * I can also cancel removing any skills from my profile.
    * I am notified when my changes to my skills are successfully saved.
    * I am notified when my changes to my skills failed to be saved.\
* As a user, I want to be able to mark my own skills as things that I am highly proficient at.
  * Acceptance Criteria:
    * I can click a button to bring up an interface to allow me to mark skills on my profile as being 'highly proficient'.
    * In this interface, I can toggle a skill as being 'highly proficient' or not.
    * I can then confirm that I am content with which skills are marked as 'highly proficient' or not. Once confirmed, all the skills on my profile are marked accordingly.
    * I can also cancel marking any skills as 'highly proficient'.
    * I am notified when my changes to my skills are successfully saved.
    * I am notified when my changes to my skills failed to be saved.\
* As a user, I want to be able to view the projects that I contributed to from my profile.
  * Acceptance Criteria:
    * On my profile, I can see a list of projects that I have contributed to.
    * In this list, I can see which projects are currently active and which ones have been marked as inactive.
    * I can also see the name and description for each of the projects.
    * Finally, I can see a summary of the skills that were used for each of the projects.
  * Technical Tasks:
    * TBD\
* As a user, I want to be able to add projects that I contributed to on my profile.
  * Acceptance Criteria:
    * I can click a button to bring up an interface to allow me to add a project to my profile.
    * In this interface, I can search by name for an existing project to add to my profile.
    * If the project I want to add exists, I can select it and confirm that I want to add it to my profile.
    * I can specify what role I played for that particular project, or just leave it as my default profile role.
    * I can't specify a blank role.
    * I can also cancel adding any new project to my profile.
    * If the project I want to add doesn't already exist, I can choose to create a new project.
    * After I've chosen to create a new project, and entered all of the relevant information to create the project, the new project is added to my profile.
    * I am notified when the project is successfully added to my profile.
    * I am notified if there were any problems with adding the project to my profile.
    * I can't add projects to my profile that don't already exist.
    * I can't add a project with a blank name to my profile.\
* As a user, I want to be able to navigate between the different sections of my profile.
  * Acceptance Criteria:
    * I can click on a set of buttons to jump me between the different sections of my profile.
    * I always know which section of my profile that I'm in because the button corresponding to the current section I'm in is highlighted as being 'active'.
      * i.e. each navigation button is highlighted as being 'active' as I scroll through my profile, or when I click on the button.
  * Technical Tasks:
    * TBD\
* As a user, I want to be able to navigate to the details page of a project from a project in the projects list on my profile.
  * Acceptance Criteria:
    * I can see an icon near each project in my profile's list indicating that I can navigate away to that project's details page.
      * i.e. the right chevron icon
    * When I click on the project or on the icon indicator, I am navigated away to that project's details page.
    * If I hit "back" in the browser navigation, I am taken back to my profile page.\
* As a user, I want to be able to search from an existing list of skills when adding a new one to my profile.
  * Acceptance Criteria:
    * When adding a new skill to my profile, I can enter text and search through an existing list of skills. I am presented with all the skills that match the text that I have entered.
    * I don't have to care about case sensitivity when searching for skills.
    * I can also just browse through the list of existing skills to see if there's any I should add.
    * If I select an existing skill to add, then all of the other acceptance criteria for adding a skill normally come into play.
    * If I don't select an existing skill, then my new skill is added to the global list of existing skills once I confirm that I want to add it to my profile. This way, other people can also add my new skill.

### Non-MVP

* As a user, I want to be able to change my avatar to a custom one.
  * Acceptance Criteria:
    * TBD

## People

* As a user, I want to be able to browse and explore a list of employees.
  * Acceptance Criteria:
    * I can click on a navigation item to bring me to a list of employees.
    * I can explore through the list of all employees, sorted alphabetically.
    * I can click on an employee to visit their profile.\
* As a user, I want to be able to find out what role other employees hold and how to contact them.
  * Acceptance Criteria:
    * On an employee's profile, I can see their name, role, and contact info (email, phone number, etc).\
* As a user, I want to be able to see what skills an employee has and which technologies they have worked with.
  * Acceptance Criteria:
    * On an employee's profile, I can see a set of the skills that the employee possesses.\
* As a user, I want to be able to know whether another employee is highly proficient in a particular skill.
  * Acceptance Criteria:
    * On an employee's profile, I can see which of their skills they have marked as being 'highly proficient' with.\
* As a user, I want to be able to see what projects an employee is currently working on/has previously worked on.
  * Acceptance Criteria:
    * On an employee's profile, I can see a list of the projects that they have contributed to.
    * I can click on one of their projects to navigate to that project's details view.

## Projects

* As a user, I want to be able to see which employees are working/have worked on a particular project.
  * Acceptance Criteria:
    * On a project's details page, I can see a list of the employees that have contributed to that project.
    * I can see each employee's avatar, their name, and the role they played for that particular project.
    * I can click on an employee's avatar to bring me to their profile page.\
* As a user, I want to be able to see what projects are actively being worked on and which ones are the most recently active.
  * Acceptance Criteria:
    * I can click on a navigation item to bring me to a list of projects.
    * I can filter this list of projects to only see the active projects.
    * I can see that the list of active projects is sorted by most recently active first.\
* As a user, I want to be able to see what projects are inactive.
  * Acceptance Criteria:
    * I can click on a navigation item to bring me to a list of projects.
    * I can filter this list of projects to only see the inactive projects.\
* As a user, I want to be able to manually add that I was a part of a particular project, and what role I played in it.
  * Acceptance Criteria:
    * On a project's details page, I can click a button to indicate that I was a part of the project.
    * I am then prompted to enter what role I played for the project, or to just use my default profile role.
    * I can then confirm that I was apart of this project.
    * I can then see that I am added to the list of contributors of the project.
    * I can also see in the project's changelog that I added myself to the project.
    * I am notified when my changes are successfully saved.
    * I am notified if there were any problems with saving the changes.
    * I can't enter a blank role when adding myself to the project.\
* As a user, I want to be able to change what role I played for a particular project (since it could be different from my primary role).
  * Acceptance Criteria:
    * On a project's details page, I can click a button to start modifying the role that I played for that project.
    * After editing the role, I can then confirm that I want to save the changes.
    * I can also cancel making any changes to the role.
    * I am notified when my changes are successfully saved.
    * I am notified if there were any problems with saving the changes.\
* As a user, I want to be able to edit the name or description of any project.
  * Acceptance Criteria:
    * On a project's details page, I can click a button to bring up an interface to edit the name or description of the project.
    * I can then change the name or description.
    * I can then confirm or cancel editing the name or description.
    * I am notified when my changes are successfully saved.
    * I am notified if there were any problems with saving the changes.
    * I can see in the project's changelog that I modified the name or description, and what the old and new values are/were.\
* As a user, I want to be able to edit the aggregate skills used by any project.
  * Acceptance Criteria:
    * On a project's details page, I can click a button to bring up an interface to add/remove skills from the project.
    * After I've added/removed skills, I can confirm or cancel the changes.
    * I am notified when my changes are successfully saved.
    * I am notified if there were any problems with saving the changes.
    * I can see in the project's changelog that I added or removed skills from the project.

### Non-MVP

* As a user, when I change my primary role, I want to have the option to update the role associated with each project that I've worked on to be my new primary role, so that I don't have to manually change one or more projects to have that updated role.
  * Acceptance Criteria:
    * TBD

## Integrations

* As a user, I want there to already exist a profile (with personal details, skills, and projects) before I even create an account, so that even if I don't create an account, other people know what skills I have and what projects I've worked on.
  * Acceptance Criteria:
    * I can have a profile that exists without me needing to create an account.
    * My automatically generated profile has a set of skills derived from the projects that I have worked on, as well as the list of active/inactive projects that I have worked on.
  * **Spike**: In order to estimate the "automatic profile generation" story, a developer needs to research the capabilities of the Jira REST APIs to determine how to pull out relevant project/user information and process it.
    * Acceptance Criteria:
      * A sample of code demonstrating querying some relevant Jira APIs, parsing out relevant data, and processing it in such a way that it will be useful for Skillhub (i.e. for storage in our database). Figuring out how to authenticate to Jira to access the APIs is implicit to this.
      * A report profiling which of the Jira APIs will be most useful to the goals of Skillhub, any potential problems regarding inability to retrieve certain data (or otherwise), and a summary of how feasible/difficult it'll be to implement the scraping service for Jira.
    * Timebox:
      * No more than 4 days to investigate + compile report.
  * **Spike**: In order to estimate the "automatic profile generation" story, a developer needs to research how to programatically clone a git repo and extract relevant user/project/skill information.
    * Acceptance Criteria:
      * A sample of code demonstrating programatically cloning a sample Bitbucket repo, parsing out relevant data, and processing it in such a way that it will be useful for Skillhub (i.e. for storage in our database).
      * A report profiling what data can be extracted from a generic git repo for the goals of Skillhub, any potential problems regarding inability to retrieve certain data (or otherwise), and a summary of how feasibly/difficult it'll be to implement the scraping service for Bitbucket/git repos in general.
    * Timebox:
      * No more than 4 days to investigate + compile report.
  * **Result from doing Spikes**: We should be able to more accurately produce an estimate for the story. i.e. given the research that was performed, and the conclusions that were made, we should have a better idea of how to go about implementing the story, and thus know roughly how to estimate it.\
* As a user, when I create an account, I want it to be associated with my automatically generated profile, if one has been generated. Otherwise, I want a blank profile to be created.
  * Acceptance Criteria:
    * When I create an account, if a profile with my email address already exists (but a user with the same email address doesn't already exist), I am logged into the app and am shown my automatically generated profile.
    * When I create an account, if a profile doesn't exist with my email address (and a user with the same email address doesn't already exist), I am logged into the app and am shown a blank profile.\
* As a user, I want my skills and projects profile to be automatically kept up-to-date based on my projects from Jira/Bitbucket/etc so that I don't have to periodically remember to update it manually.
  * Acceptance Criteria:
    * TBD\
* As a user, I want new Jira/Bitbucket/etc projects to be automatically imported so that I don't have to manually add them every time a new one is created.
  * Acceptance Criteria:
    * TBD

## Search

* As a user, I want to be able to search for employees by their name.
  * Acceptance Criteria:
    * TBD\
* As a user, I want to be able to search for employees by their skills.
  * Acceptance Criteria:
    * TBD\
* As a user, I want to be able to search for employees by their role.
  * Acceptance Criteria:
    * TBD\
* As a user, I want to be able to search for projects by their name.
  * Acceptance Criteria:
    * TBD\
* As a user, I want to be able to search for projects by the skills they used.
  * Acceptance Criteria:
    * TBD\
* As a user, I want to be able to search for projects by the roles that people played for them.
  * Acceptance Criteria:
    * TBD

# By CRUD

## Create

* As a user, I want to be able to create an account.
* As a user, I want to be able to login to my account.
* As a user, I want to be able to logout from my account.

## Read

* As a user, I want to be able to see what projects an employee is currently working on.
* As a user, I want to be able to see what projects an employee has previously worked on.
* As a user, I want to be able to see which employees are working on a particular project.
* As a user, I want to be able to see what projects are actively being worked on.
* As a user, I want to be able to see what projects are inactive.
* As a user, I want to be able to know whether another employee is highly skilled with a particular technology (as opposed to 'just' knowledgeable).
* As a user, I want to be able to see what skills an employee has and which technologies they have worked with.
* As a user, I want to be able to see my personal profile when I login.

## Import

* As a user, when I create an account, I want it to be associated with my automatically generated profile, if one has been generated. Otherwise, I want a blank profile to be created.
* As a user, I want my skills and projects profile to be automatically kept up-to-date based on my projects from Jira/Bitbucket/etc so that I don't have to periodically remember to update it manually.
* As a user, I want new Jira/Bitbucket/etc projects to be automatically imported so that I don't have to manually add them every time a new one is created.
* As a user, I want to be able to manually add that I was a part of a particular project, and what role I played in it (if I didn't get automatically picked up by Jira/Bitbucket/etc).

## Update

* As a user, I want to be able to be able to update my profile of skills and projects.
* As a user, I want to be able to manually add skills that I have (for those that didn't get automatically picked up by Jira/Bitbucket/etc).
* As a user, I want to be able to change what role I played for a particular project (since it could be different from my primary role).
* As a user, when I change my primary role, I want to have the option to update the role associated with each project that I've worked on to be my new primary role, so that I don't have to manually change one or more projects to have that updated role.

## Search

* As a user, I want to be able to search for employees by their skills.
* As a user, I want to be able to find out what role(s) other employees hold.
* As a user, I want to be able to find other employees based on their role(s).
* As a user, I want to be able to find what role an employee played for a particular project (since this could be separate from their primary role).
* As a user, I want to be able to sort projects by most recently active.

# Stretch Goals (unsorted)

* As a user, I want to be able to find out the relations between employees (i.e. who manages 

  who, or who is managed by who). 
* As a user, I want to be able to edit the employees that work under me.
* As a user, I want to be able to vouch for the skills of other employees.
* As a user, I want to be able to add other employees to projects we have worked on together.
* As a user, I want to be able to message other employees I find through search.
* As an administrator, I want to be able to edit all employee data on the platform.
* As an administrator, I want to be able to control which service account(s) is/are used to connect to Jira/Bitbucket/etc.
* As a user, I want to be able to manually mark a project as inactive.

  As a user, I want to be able to manually mark a project as active (until the 'inactive period' hits the project again).