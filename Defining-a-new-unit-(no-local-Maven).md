This page describes the same scenario as shown [here](https://github.com/qudt/qudt-public-repo/wiki/Creating-a-brand-new-unit-%E2%80%90-minimum-approach), but for a user who cannot (or decides not to) install Maven on their local machine. Instead the user relies on the Actions built in to the QUDT repository running on the GitHub remote.

**Important**: Please follow our [git best practices](./GoodGitPractices) to create a fork, and a branch on your fork in which to make your changes. The reason is that you will then be able to validate your changes using our CI/CD workflow, which is executed automatically when you create a Pull Request. For GitHub security reasons, executing this workflow is only possible within your own fork. If you have just created your fork, first [enable Actions on it](./GoodGitPractices#one-time-setup-enable-actions-on-your-fork); otherwise none of the builds or Action buttons described below will run.

You still follow a similar development loop until you get no errors, but will be clicking the Actions buttons instead of typing Maven commands.

<img width="1204" height="969" alt="image" src="https://github.com/user-attachments/assets/eb98d6b9-144c-4915-b11e-ee282c2304d1" />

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

If not, choose the "Pull requests" tab on the page. Either way, go ahead and press the button to create a pull request, but **BE CAREFUL! DO NOT ACCEPT** the default destination for the pull request, which is shown here:
<img width="1104" height="185" alt="image" src="https://github.com/user-attachments/assets/93f70713-4e41-4b11-b20f-e4fd549490e1" />

Instead, choose your fork's main branch as the destination, so that it looks like this:
<img width="909" height="143" alt="image" src="https://github.com/user-attachments/assets/c90603f0-f1b0-41c5-8d0c-f3b0b77c85d7" />

After the automated build runs, the next screen should look something like this:
<img width="908" height="291" alt="image" src="https://github.com/user-attachments/assets/dba12d41-45f3-44b2-ad8f-3361647f5990" />

Whoops! We need to click on the "CI Build" line to see why it failed. It says
```
Directory src/main changed without an update of CHANGELOG.md, this is not allowed. Please update CHANGELOG.md
```

Indeed, every new pull request requires an entry in CHANGELOG.md so that people know what has changed. Back to your local machine, do a 'git pull' to make sure you are in sync, then go ahead and make an entry in CHANGELOG.md - instructions are at the top of the file. Then, do the normal git add, commit and push sequence. The GitHub web page reruns the validation automatically. This time, it fails again, with the following message near the end of the build output:
```
Error:  Run 'mvn spotless:apply' to fix these violations.
```

This is because the edited units file needs to be re-serialized. This is the point where we can make use of the Action buttons:

<img width="356" height="352" alt="image" src="https://github.com/user-attachments/assets/dca1cb83-de93-4c24-ba30-cb52a9cc35a9" />

Click on the run 'mvn spotless:apply' button. You will be presented with a 'Run workflow' button on the right hand side of the screen. Click it, and be sure to choose your new branch in the pull-down:

<img width="335" height="187" alt="image" src="https://github.com/user-attachments/assets/94298970-b423-476f-87a4-22845d698c2a" />

You should see the Action status window where you can watch the workflow running. Once the action is done, you can re-run the build process that will validate the pull request. On the left of the screen is the list of Actions. Choose the one labeled "Manual Validation Build", and always choose your new branch from the pull-down menu, as before.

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

This error requires us to manually add some labels. What we need to do is 'git pull' to our local machine to make further changes. When you open the file for editing, you will also be in for a nice surprise: The build routine added a bunch of triples to your new unit definition, including a second unit! It should look like this:
```
unit:RANDOM
  a qudt:ContextualUnit, qudt:Unit ;
  rdfs:isDefinedBy <http://qudt.org/$$QUDT_VERSION$$/vocab/unit> .

unit:RANDOM-M-SEC
  a qudt:Unit ;
  qudt:conversionMultiplier 0.0 ;
  qudt:conversionMultiplierSN 0.0E0 ;
  rdfs:isDefinedBy <http://qudt.org/$$QUDT_VERSION$$/vocab/unit> .
```

Add the new labels so that it looks something like this:
```
unit:RANDOM
  a qudt:ContextualUnit, qudt:Unit ;
  rdfs:isDefinedBy <http://qudt.org/$$QUDT_VERSION$$/vocab/unit> ;
  rdfs:label "Random" .

unit:RANDOM-M-SEC
  a qudt:Unit ;
  qudt:conversionMultiplier 0.0 ;
  qudt:conversionMultiplierSN 0.0E0 ;
  rdfs:isDefinedBy <http://qudt.org/$$QUDT_VERSION$$/vocab/unit> ;
  rdfs:label "Random Metre Second".
```

Then, do the normal git add, commit and push sequence.

If you get a 'spotless:apply' error like above, you know what to do. Click the 'mvn spotless:apply' Action button. Then click the 'Manual Validation Build' button.

At this point, you will get another build error:
```
[INFO]         SHACL VALIDATION REPORT
[INFO]         =======================
[INFO]         
[INFO]         Severity  : http://qudt.org/vocab/unit/RANDOM
[INFO]         Focus node: Violation
[INFO]         Message   : <http://qudt.org/vocab/unit/RANDOM>: dimension vector is missing and no way to derive it (no qudt:scalingOf, no qudt:hasFactorUnit present)
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
```

This is because it has no way of knowing what this new unit called unit:RANDOM is. So, do a git pull and edit the definition like something like this:
```
unit:RANDOM
  a qudt:ContextualUnit, qudt:Unit ;
  qudt:hasDimensionVector qkdv:A0E0L0I0M0H0T0D1 ;
  rdfs:isDefinedBy <http://qudt.org/$$QUDT_VERSION$$/vocab/unit> ;
  rdfs:label "Random" .
```

Here, I declared RANDOM to be dimensionless.

Back to another round of git add, commit, push...

If the **automatic** build gives an error saying to run 'mvn -Pfix install', this is the one place you should ignore that and just run 'Manual Validation Build' instead. (It will run the -Pfix profile as part of the validation).

If this runs without error, congratulations! Do a git pull and take a look at the file. It should look like this:
```
unit:RANDOM
  a qudt:ContextualUnit, qudt:Unit ;
  qudt:conversionMultiplier 0.0 ;
  qudt:conversionMultiplierSN 0.0E0 ;
  qudt:hasDimensionVector qkdv:A0E0L0I0M0H0T0D1 ;
  rdfs:isDefinedBy <http://qudt.org/$$QUDT_VERSION$$/vocab/unit> ;
  rdfs:label "Random" ;
  rdfs:label "Random"@en .

unit:RANDOM-M-SEC
  a qudt:ContextualUnit, qudt:Unit ;
  qudt:conversionMultiplier 0.0 ;
  qudt:conversionMultiplierSN 0.0E0 ;
  qudt:hasDimensionVector qkdv:A0E0L1I0M0H0T1D0 ;
  rdfs:isDefinedBy <http://qudt.org/$$QUDT_VERSION$$/vocab/unit> ;
  rdfs:label "Random Meter Second"@en-US ;
  rdfs:label "Random Metre Second" ;
  rdfs:label "Random Metre Second"@en .
```

The new entries are still missing some triples that really ought to be there:
- dcterms:description
- qudt:applicableSystem
- qudt:unitForQuantityKind or qudt:categorizedByQuantityKind (see the [wiki](https://github.com/qudt/qudt-public-repo/wiki/Commensurability-Composition-Semantics-and-Context) for a discussion of commensurability)
- qudt:informativeReference
- qudt:symbol

Once you have filled in any additional triples and are getting no errors after rerunning the build, you have basically completed steps 1-8 of our [GoodGitPractices](https://github.com/qudt/qudt-public-repo/wiki/GoodGitPractices). Carry on, starting at step 9.



