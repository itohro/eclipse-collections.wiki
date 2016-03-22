There are couple of steps you need to take care before building Eclipse Collections in Eclipse IDE. 

## Required Eclipse plugins
You need to install Eclipse plugins below to build Eclipse Collections project in Eclipse.

#### m2eclipse
https://www.eclipse.org/m2e/

#### scala-ide
http://scala-ide.org/

#### m2eclipse-scala
https://github.com/sonatype/m2eclipse-scala

## Prepare project codebase

Make sure to run the steps below.

##### 1. Name the cloned project as "eclipse-collections-parent" (or something similar) 
This is to avoid naming conflict with the sub-module "eclipse-collections".

```
git clone YOUR_FORK_REPO eclipse-collections-parent
```

##### 2. Rebase `eclipse-compile` branch onto `master`. 
This step is not always necessary if `eclipse-compile` is already rebased, but it's just safe to run anyways. 

```
git checkout -b eclipse-compile origin/eclipse-compile
git rebase --onto master origin/eclipse-compile^ origin/eclipse-compile
```

##### 3. Create your own branch on top of `eclipse-compile` branch.

```
git checkout -b YOUR_BRANCH_NAME eclipse-compile
```


## Run code generation

The Eclipse Collections build performs code generation to create primitive collections. Run the full build once before opening your IDE.

```
$ mvn install -DskipTests=true
```

## Import the project into Eclipse IDE
Open Eclipse and import the project with `File` => `Import...` => `General` => `Existing Projects into Workspace` => Select root directory as "eclipse-collections-parent", select "Search for nested projects", then click "Finish".

Now your project is ready to develop!

## Getting ready to submit pull request

Once you made changes, rebase your branch onto master with the command below before submitting pull-request. 

```
git fetch --all
git rebase --onto master eclipse-compile YOUR_BRANCH_NAME
```

If your changes include files in `eclipse-compile` branch, this step may cause merge conflicts. In case of merge conflicts, discuss with collections-dev@eclipse.org for the right course of actions.
