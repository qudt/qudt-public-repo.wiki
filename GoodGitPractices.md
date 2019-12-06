# QUDT Best Practices for Github

This is a brief cheat sheet for good practices as we use Github for QUDT.
There are essentially three stages:

1. [Making changes to file(s)](./GoodGitPractices.md#Making-changes-to-file(s))
1. [Submitting a pull request for review](./GoodGitPractices.md#Submitting-a-pull-request-for-review)
1. [Reviewing and merging](./GoodGitPractices.md#Reviewing-and-merging)


## Making changes to file(s)
1. Ensure you are up to date:
```
    git checkout master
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
7. Bring in the latest changes in master before you push:
```
    git checkout master
    git pull
    git checkout srr-mynewbranch
    git merge master
```
8. Push your branch to the remote. The first time, you'll need to create the branch on the remote:
```
    git push --set-upstream origin srr-mynewbranch
```
   Later, when you are on your branch, you can just say
```
    git push
```


## Submitting a pull request for review
1. This is most easily done via the Github website. Once you have pushed your branch, 
   it will show up under the "branches" tab. Just click the button that says "New pull request"



## Reviewing and merging
(done by a member of the Approver team).
1. I'll leave this for now. The github website is fairly clear on this, and it checks for conflicts
   and offers a button to do the merge.
   
   (File last modified 2019-11-07 by Jack Hodges)
