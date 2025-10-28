This page describes the same scenario as shown here, but for a user who cannot (or decides not to) install Maven on their local machine. Instead the user relies on the Actions built in to the QUDT repository running on the GitHub remote.

You still follow the same development loop until you get no errors...

<img width="1213" height="849" alt="image" src="https://github.com/user-attachments/assets/df70c7b3-b634-4648-a266-83352f377a8c" />

...but this time you will run the Maven routines as described below. You should have created a fork of the QUDT repository (https://github.com/qudt/qudt-public-repo) and cloned that fork to your local environment. Then you create a new branch where you will do your editing. (See the diagram at the top of [this page](https://github.com/qudt/qudt-public-repo/wiki/GoodGitPractices) as a refresher).


First, create a new edit in src/main/rdf/vocab/unit/VOCAB_QUDT-UNITS-ALL.ttl 
```
unit:RANDOM-M-SEC
a qudt:Unit ;
.
```
Do the normal git add, git commit and git push commands to push your changes to your fork's remote. Again, refer to our [Good Git Practices page](https://github.com/qudt/qudt-public-repo/wiki/GoodGitPractices) for the details of how to do this.

Now, instead of running the Maven routines on your local machine, do the following. The first time you push your new branch to your remote, you should see something like this on the remote's homepage:
<img width="908" height="58" alt="image" src="https://github.com/user-attachments/assets/22b96f8c-af6c-43b0-80d9-3652cc5c8d82" />

Go ahead and press the button to create a pull request, but **BE CAREFUL! DO NOT ACCEPT** the default destination for the pull request, which is shown here:
<img width="1104" height="185" alt="image" src="https://github.com/user-attachments/assets/93f70713-4e41-4b11-b20f-e4fd549490e1" />

Instead, choose your fork's main branch as the destination, so that it looks like this:
<img width="909" height="143" alt="image" src="https://github.com/user-attachments/assets/c90603f0-f1b0-41c5-8d0c-f3b0b77c85d7" />

The next screen should look something like this:
<img width="908" height="291" alt="image" src="https://github.com/user-attachments/assets/dba12d41-45f3-44b2-ad8f-3361647f5990" />

Whoops! We need to click on the "CI Build" line to see why it failed. It says
```
Directory src/main changed without an update of CHANGELOG.md, this is not allowed. Please update CHANGELOG.md
```

Indeed, every new pull request requires an entry in CHANGELOG.md so that people know what has changed. Go ahead and make an entry - instructions are at the top of the file. Then, do the normal git add, commit and push sequence. The GitHub web page reruns the validation automatically. This time, it fails again, with the following message near the end of the build output:
```
Error:  Run 'mvn spotless:apply' to fix these violations.
```

This is because the edited units file needs to be re-serialized. This the point where we can make use of the Action buttons:

<img width="359" height="316" alt="image" src="https://github.com/user-attachments/assets/0ac92c5d-3d61-4445-bed1-401d6428b6ae" />

Click on the run 'mvn spotless:apply' button. You will be presented with a 'Run workflow' button on the right hand side of the screen. Click it, and be sure to choose your new branch in the pull-down:

<img width="335" height="187" alt="image" src="https://github.com/user-attachments/assets/94298970-b423-476f-87a4-22845d698c2a" />

You should see the Action status window where you can watch the workflow running. Once the action is done, you can re-run the build process that will validate the pull request. It runs automatically with each push to the remote, but this time, since the serialization was done on the remote, you need to manually invoke it. On the left of the screen is the list of Actions. Choose the one labeled "Manual Validation Build", and always choose your new branch from the pull-down menu, as before.

This time, the following error is generated:
```
[INFO]         SHACL VALIDATION REPORT
[INFO]         =======================
[INFO]         
[INFO]         Severity  : http://qudt.org/vocab/unit/RANDOM
[INFO]         Focus node: Violation
[INFO]         Message   : A rdfs:label is required.
[INFO]         
[INFO]         Severity  : http://qudt.org/vocab/unit/RANDOM
[INFO]         Focus node: Violation
[INFO]         Message   : Property needs to have at least 1 value
[INFO]         
[INFO]         Severity  : http://qudt.org/vocab/unit/RANDOM-M-SEC
[INFO]         Focus node: Violation
[INFO]         Message   : A rdfs:label is required.
[INFO]         
[INFO]         Severity  : http://qudt.org/vocab/unit/RANDOM-M-SEC
[INFO]         Focus node: Violation
[INFO]         Message   : Property needs to have at least 1 value
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
```

This error requires us to manually add some labels. What we need to do is 'git pull' to our local machine to make further changes. When you open the file for editing, you will also be in for a nice surprise: The -Pfix routine added a bunch of triples to your new unit definition, including a second unit!

```


