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

##### 2. Use your `master` branch to track `ecj-workarounds` branch

Add eclipse-collections repository as `upstream`.

```
git remote add upstream git@github.com:eclipse/eclipse-collections.git
```

Use `master` branch to track `ecj-workarounds` branch.
```
git fetch upstream
git checkout upstream/ecj-workarounds -b ecj-workarounds
git checkout -b master
```

\*Last command above `git checkout -b master` might cause an error "fatal: A branch named 'master' already exist", if you already have master branch. In that case, you can run the commands below instead. **Be careful on this step**, as it will override any new commits in local master that are not saved. If you already have some commits you want to keep, you might want to rebase the new commits onto other branch first, 

```
git checkout master
git reset --hard ecj-workarounds
```

At this point, your local repo is ready to make changes. Move to [Run code generation](#run-code-generation).

##### 3. Keep up with `upstream/ecj-workarounds` branch

While you're making changes, `upstream/ecj-workarounds` branch might move on top of the latest `upstream/master`. If you want to keep up with the move, you can run the commands below during your development.

```
git fetch upstream
git rebase --onto upstream/ecj-workarounds ecj-workarounds master
git branch -D ecj-workarounds
git checkout upstream/ecj-workarounds -b ecj-workarounds
git checkout master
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

Once you made changes and commit to master, there are 2 potential steps depending on whether upstream `ecj-workarounds` branch has moved or not. 

If upstream `ecj-workarounds` hasn't moved.
```
git fetch --upstream
git rebase upstream/master
git push origin master
```

If upstream `ecj-workarounds` has moved.
```
git fetch --upstream
git rebase --onto upstream/master ecj-workarounds master
git push origin master
```

If your changes include files in `ecj-workarounds` branch, the rebase step may cause conflicts. In case of conflicts, discuss with collections-dev@eclipse.org for the right course of actions.