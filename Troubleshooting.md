This section is to provide information about common problems you might encounter when using hmrc-frontend-scaffold.

# Not a git repository

```console
[error] fatal: not a git repository (or any of the parent directories): .git
```

## Solution

You should only get this problem when creating projects locally as you do not get a git repository automatically. This should not happen when you create services through the create-a-repository process as the git repository is created for you.

To fix this issue simply cd into the project and run:
```console
git init
```

# Missing repository.yaml

```console
java.lang.RuntimeException: SbtAutoBuildPlugin - Error, please fix: Unable to find repository.yaml file at...
```

## Solution

You must add a `repository.yaml` file to the route of the project. For public repositories use [this](https://github.com/hmrc/hmrc-frontend-scaffold.g8/blob/main/repository.yaml) and for private repositories please take an example from another private repository.

# No initial commit

```console
org.eclipse.jgit.api.errors.RefNotFoundException: Ref HEAD cannot be resolved
``` 

## Solution

You should only get this problem when creating projects locally as you do not get a git repository and initial commit automatically. This should not happen when you create services through the create-a-repository process as the initial commit is added during the build.

To fix this issue simply add and commit all of the initial scaffolded files.

# Failing controller unit test

```console
1) Error injecting constructor, java.util.concurrent.TimeoutException: Futures timed out after [5 seconds]
[info]   at repositories.SessionRepository.<init>(SessionRepository.scala:37)
[info]   at repositories.SessionRepository.class(SessionRepository.scala:34)
[info]   while locating repositories.SessionRepository
```

## Solution

You might see this error if you are running the unit tests on a scaffolded project. The fix is to check that you have mongo installed and running correctly on port 27017.

# Failing to compile routes references

```console
[error] /app/views/StringPageView.scala.html:31:33: value StringPageController is not a member of object controllers.routes
[error]     @formHelper(action = routes.StringPageController.onSubmit(mode)) {
[error]                                 ^
```

## Solution

When using scaffolds to generate pages the scaffold initially creates all of the new pages that you need. You also need to remember to run the  `migrate.sh` script. This will edit the existing files for you - one of which being the routes file. If you don't do the migration then the entry for the new page won't be in `app.routes` and thus won't be in reverse routes, which causes the above error.