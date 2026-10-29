This is a brief cheat sheet for good practices as we use Github for QUDT.
For general guidance on contributing to public projects on Github, please see [this guidance](https://opensource.guide/how-to-contribute/#how-to-submit-a-contribution), and in particular the section on [submitting a pull request.](https://opensource.guide/how-to-contribute/#opening-a-pull-request)
There are essentially three stages:

1. [Making changes to file(s)](./GoodGitPractices#Making-changes-to-file(s))
1. [Submitting a pull request for review](./GoodGitPractices#Submitting-a-pull-request-for-review)
1. [Reviewing and merging](./GoodGitPractices#Reviewing-and-merging)

Here's a picture showing the relationships between the public repo and your fork:
<img width="1225" height="622" alt="image" src="https://github.com/user-attachments/assets/3ddfe37f-2465-4073-80eb-650878d45952" />
Why all this complicated fork and branch creation, you might ask? The reason is that you will then be able to validate your changes using our CI/CD workflow, which is executed automatically when you create a Pull Request. For GitHub security reasons, executing this workflow is only possible within your own fork.

## One-time setup: enable Actions on your fork

GitHub turns off workflows on a newly created fork. Before you rely on the automatic validation or the Action buttons, open the **Actions** tab of your fork. If you see "Workflows aren't being run on this forked repository", click **I understand my workflows, go ahead and enable them**. Until you do this, pull requests on your fork show no build, and the Action buttons (such as "Manual Validation Build") are not available.

## Making changes to file(s)


1. Ensure you are up to date on your fork of the repo:
```
    git checkout main
    git pull
```

2. Create a new branch for your work. Please name your branch beginning with your initials, a hyphen, then 
   some topical name:
```
    git checkout -b srr-mynewbranch
```
3. Do all your changes and additions and testing on this branch (srr-mynewbranch in above example). This might last for days or more. 
4. Check that all the changed files are the ones you intended using the 'git status' command below.
```
    git status
```
5. If so, add them for tracking (you can also add individual files or files satisfying regular expressions):
```
    git add -A
```
6. Frequently commit, so that each change can be tracked and rolled back if needed.
```
    git commit -m 'Descriptive message about the change'
```
7. Keep your fork in sync with the QUDT remote, and bring in any latest changes in main before you push by **merging**:
```
    git checkout main
    git pull
    git checkout srr-mynewbranch
    git merge main
```
8. If you have Maven installed locally, validate the files with Maven (see [how to set up your build environment](https://github.com/qudt/qudt-public-repo/blob/main/BUILDING.md)). If you don't do this step, you must do step 10 below. 
```
   mvn spotless:apply install
   mvn install
```
   If you changed a SHACL schema (under `src/main/rdf/schema/shacl/`), also [re-derive the OWL schemas](./Re-deriving-the-OWL-schemas#with-maven-installed) and commit them.

9. Push your branch to your fork. The first time, you'll need to create the branch on your remote fork:
```
    git push --set-upstream origin srr-mynewbranch
```
   Later, when you are on your branch, you can just say
```
    git push
```

 10. If you did not validate the files locally using Maven, do it now on the GitHub website. This is summarized below, but please see [this tutorial](https://github.com/qudt/qudt-public-repo/wiki/Defining-a-new-unit-(no-local-Maven)) for a detailed walk-through of using Maven on the GitHub website.
 -  a. Go to the GitHub website for your fork after you pushed your changes.
 -  b. Create a Pull Request to merge your new branch into the main branch ***on your fork***. Be careful with this step, because the default behavior on GitHub is to create the Pull Request to merge your new branch to the main branch on the qudt-public-repo main branch. That is not as good because you will not be able to readily invoke any of the Actions that are available, and the automatic workflow will halt until one of the QUDT codeowners approves the workflow run. So when creating the Pull Request, make sure to select the destination of the PR to be your own fork's main branch.
 -  c. The automatic workflow will validate your changes. Once the Pull Request has been created, the workflow will run each time you push from your local machine. If no workflow starts, you have not yet [enabled Actions on your fork](./GoodGitPractices#one-time-setup-enable-actions-on-your-fork).
 -  d. If your changes include a schema file, the workflow also checks that the OWL schemas are up to date. If it reports that they are not, see [Re-deriving the OWL schemas](./Re-deriving-the-OWL-schemas).

 11. Once you have passed validation, merge the PR of your branch to the main branch on your fork. Then, submit a Pull Request from the main branch on your fork, to the main branch on the qudt remote.

## Before Submitting a pull request to the QUDT public repo

Each PR will be squashed (all commits will be aggregated into one). The admins will try to create a good commit message from your commit history, but if you squash your commits before submitting the PR, you have more control over that message.

Please use this checklist:

- [ ] I have built the project locally with `mvn install` and it succeeded, or I validated my branch on the GitHub website as described above
- [ ] I have added an entry to the [CHANGELOG.md](/qudt/qudt-public-repo/blob/main/CHANGELOG.md)


## Submitting a pull request for review
1. Go to the Github website once you have pushed your branch.
2. Navigate to the code -> branches tab.
3. Click "New pull request". Pay attention to what the pull-downs say about what repository and branch is being merged into what other repository and branch. 
4. Select your own fork/main branch as source and the qudt/qudt-public-repo main branch as target.
5. Optional: Give the qudt admins access to your branch, so they can fix minor things without having to get back to you (speeds things up)
6. Submit the pull request
7. Wait until the results of the server-side build is displayed. If there is a problem, have a look at the details and try to fix it. If you cannot, the admins will look into it.


## Reviewing and merging
Reviewing your submission is done by a member of the QUDT team, using the GitHub approval process.

   
   (File last modified 2025-10-22 by steveraysteveray)
