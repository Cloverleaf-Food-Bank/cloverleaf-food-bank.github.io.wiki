## Purpose & Scope

To outline the workflow for a development issue on the CAEAP website from initial ask through development, deployment, and stakeholder notification. This doc is largely intended for developers of the CAEAP website.

## Workflow Procedure

### Prep

1. However the ask is made by a CAEAP stakeholder, whether by phone, email, verbal, etc., the first step is is to create a **Github issue** using BDD user stories and scenarios where appropriate. Creating an issue is important as the open issues list allow us to keep track of outstanding issues and the closed issues list allows us to track changes made to the website (outside of routine data updates).

2. In Github, merge `internet` into `main` to account for any recent updates made by the CAEAP Director.

3. Create a new remote git branch from main in Github - there is no firm naming convention to link the issue to the MR, but it's a best practice to keep them related.

4. In your local git repo, checkout `main` and pull from origin.

5. Now, checkout a new local git branch based on the issue branch using `git checkout --track origin/<branch-name>`

### Development

6. Do the actual work for the issue, making sure to commit and push at the end of each working session.

7. Test everything locally with `bundle exec jekyll serve` checking in the browser at `http://localhost:4000`

### Deployment

8. Go into Github, create and execute a pull request which merges `internet` into `main`

9. Create and execute another pull request for merging your feature branch into `main'

10. Create and execute another pull request which merges `main` into `internet`

### Notification & Follow-Up

11. Write an email to caeap1983@gmail.com and kjohnson@st-elizabeth.org describing the change

12. Delete both the remote and local git branches for the issue

13. Close the issue in Github