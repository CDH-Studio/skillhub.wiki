Note: These are not in any particular order.

- Accessibility
    * Reason: Government rules enforce that apps be accessible for all people.
    * This would include things like adding aria tags, improving colour contrast, etc.

- Internationalization (French)
    * Reason: Government rules also enforce that apps be accessible in French.
    * This would require bringing in an i18n library so that text can be dynamically swapped out for each language.
    * Additionally, it would require adding a flag to the user's account for their current language, and updating this at the backend and frontend levels (database and Redux store).

- Reduce technical debt
    * Reason: In order to hit MVP by the deadline, we switched from prioritizing quality to speed. As such, there is a large amount of refactoring and test writing that is required to get all of the services up to snuff.

- Throw out the Frontend and rebuild it from scratch
    * Reason: This would probably be the easiest path to enabling accessibility, especially considering the messy state that the frontend is in.

- Make the Scraper more robust
    * Reason: Next to no error handling, questionable fuzzy email matching, usage of names as identifiers instead of emails, etc.

- Increase amount of types of scraped data (e.g. department)
    * Reason: The Scraper only gets name and email address currently. 
    * Would probably want to integrate with another API/resource to get more info.

- Improve contributors classifier
    * Reason: The ML model for the contributors classifier is rather heavily influenced by some heuristic rules.
    * It could be improved by actually going through the process of manually labelling some 'project -> contributor' data.

- Improve skills 'classifier'
    * Reason: It only uses very simple heuristic rules.
    * Could be improved with some advanced rules or some machine learning.

- Security audit on... everything
    * Reason: You can't trust that anything students have done is anywhere close to secure. A security audit on all the code and dependencies would be necessary.

- Remove seed data
    * Reason: No need for people to see it.

- Make Scraper run on a schedule
    * Reason: Due to permission limitations with OpenShift, we didn't have access to the `CronJob` object. As such, the Scraper isn't setup to run on a schedule right now -- it only runs through manual triggering.
    * This could happen by setting up a cron job outside of OpenShift to run the Scraper, or by getting permissions to use the `CronJob` object in OpenShift.

- CI/CD for OpenShift
    * Reason: Any production quality app is automatically linted/tested/deployed. No one should have to manually deploy to the OpenShift cluster.
    * This could only be (effectively) accomplished by moving (or at least, forking) the Skillhub repo to Bitbucket, so that Bitbucket can post commit events to OpenShift to automatically trigger builds; can't do this from Github since it's outside the network.
    * The CI/CD pipeline could be built using regular OpenShift `Build` objects.

- Everything in the backlog
    * Reason: Although we 'met' MVP, there are still a number of items in the backlog that were (for one reason or another) moved outside the scope of MVP.
    * Would want to complete those items to improve the user experience.

- Email verification on signup
    * Reason: This is kind of a big missing feature. Without verifiying people's emails on signup, they can just take other people's profiles.
    * There are semi-standard ways to implement this in Feathers (the Backend).

- Decouple from Kubails
    * Reason: Nobody else knows/understands Kubails, and the docs for it don't yet exist. As such, it shouldn't be used for a production grade application.
    * This would require setting up the Helm templates with just regular `values.yaml` files, instead of relying on the `kubails.json` for values.
    * Additionally, this would require removing everything related to GCP: the Cloud Build pipeline definition, the Terraform configs, etc.

- Multi-skill search
    * Reason: Another noteworthy feature that people have requested. 
    * Note that there isn't a ticket in the backlog for this.

- Modify all Dockerfiles to run as non-root users
    * Reason: Although the current Dockerfiles work on OpenShift, it is best practice from a security standpoint to run as a non-root user.
    * The Scraper's Dockerfile has already been modified in this way, so it can be used as an example.

- Increase replica counts
    * Reason: A production quality app shouldn't rely on single instances of each service to run.
    * As such, just need to up the replica counts for each service to at least 2, preferably 3. 
    * Would be even better for HA to spread the replicas over multiple data centres, but I doubt that's really a thing with the OpenShift cluster...

- Setup database backups
    * Reason: No reasonable production system runs without backups. This one should be obvious.

- Improve logging + log aggregation
    * Reason: No reasonable production system runs without a robust logging system. This one should also be obvious.

- Setup monitoring/alerting on OpenShift
    * Reason: No reasonable production system runs without a robust monitoring system. This one should be doubly obvious.

- Improve cross-browser compatibility
    * Reason: Although Skillhub (should) run in all major browsers (including IE11), there are still some cross-browser discrependancies that should be fixed (e.g. some spacing issues, some minor layout issues).

- Change authentication to Jira/Bitbucket to use service accounts instead of Devin's credentials
    * Reason: Devin's accounts will probably get shut down, so the Scraper will fail to function.
    * Can remediate by setting up a 'dummy' (i.e. service) account on Jira/Bitbucket, and using its credentials in the scraper secrets.

- Move the database off the cluster and onto a dedicated server or use a DBaaS
    * Reason: Traditionally, it hasn't been the greatest idea to run a database as a container on a container orchestration platform. The database should be moved to somewhere more robust for a production quality deployment.
    * Or, at the very least, it should be allocated more than the current 5GB for persistent storage that was used when setting it up.