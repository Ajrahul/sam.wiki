# Flow

![](waterfall.jpg)

The goal of Flow is to provide a consitent development and releasing model for all projects using git.

It uses a git branching model aimed to keep all work in seperate branches and supports releasing work in groups or indiviudally.

To simply the development process a collection of command line tasks are provided to support each step of the development workflow.

***

## Branching Model

Feature branches are used for each ticket and are based off master.
Each feature uses the branch name `<project>/feature/<feature>`.

A Develop branch is used to publish feature branches for peer testing.
Runs on testing server.

Release branches group one or more feature branches and are based off master.
Each release uses the branch name `<project>/release/<feature>`.

Release tags are snapshots of release branches and used to test on stage then deployed to production.

Feature and Release branches are deleted one the release has been deployed to production.

***

## Flow uses the following User Roles

*Developer*

 * Create feature branches
 * Develop code
 * Push features to develop
 * Create pull requests to merge features to release branch

*Peer Tester*

 * Tests feature branches for functionality and code quality

*Release Manager*

 * Select features for specific releases
 * Creates release tags
 * Approves pull requests to merge features to release
 * Publish release to staging server
 * Ensure all features in the release are tested

***
## Project Types

Projects are seperated into 2 types, daily release and jira release.

The project type is configured with a config value `daily_release=true|false` in the project file.

### Daily Release

Daily release is used for projects which create tickets and release continually with out grouping features into releases.

They use a 3 digit incrementing version number: `0.1.9`, `0.2.0`

Flow will guess the version number for you by looking at the last tag in your project and incrementing the number.

The project name is added to the version number so the release name looks like:

 * `drupal-ctau.0.0.1`
 * `drupal-ctau.0.0.2`
 * `drupal-etau.0.0.1`

Adding the project name to the version allows support for our drupal deployment which has multiple projects on the same repository.

### Jira Release

Jira release projects are used when the project has a scheduled release prosess, creating jira fix versions and assigning tickets to specific releases.

The flow release name should be the name of the next pending jira release.
Flow will request the next name from jira so ensure the release already exists.

***

## Jira Process

![](jira.png)

***

## Workflow

![](workflow.png)

***

## General Guidelines

### Feature branches

Each feature branch is one releasable change which should line up with one jira issue.
If the issue is large and includes sub tasks the feature branch is created for the parent issue so that all work is packaged together and released at the same time.

Use the issue name as the feature branch name.

### Commit messages

Use the jira issue name in the commit message and be descriptive about the change you made.

### Commit often

Commit to your feature reqularly even if its broken.  Working in branches means you don't need to worry about affecting other developers with your changes until you merge your branch.

### Collaborating

It is possible to collaborate with developers on a single feature branch which can be useful when working on a large issue with sub tasks. One feature branch can be created for the parent issue, while each developer works on sub tasks.

When working on a shared branch it is important to commit and update often to keep in sync with changes.

If your feature depends on work in another branch you can develop against the other branch but commit on your own.

For example if your branch FEAT-2 is theming a module provided in FEAT-1 you can checkout FEAT-1, do your development then switch back to your FEAT-2 branch and commit.

	$> flow use
	   Enter branch name: FEAT-1

Make your changes then switch back to your feature and commit.

	$> flow return commit


## Flow command line tasks

Flow itself is a set of phing tasks which handles all the git branching and merging and includes support for github pull requests, jira status changes, code standards, and testing.

Phing is a project build system based on Apache ant. It use of simple XML build files and extensible PHP task classes to create a highly flexible build framework.

Flow is written in a single flow.xml as a set of phing tasks.
Custom php tasks handle our specific needs like creating github pull requests and jira integration.

Written in plain xml phing is designed to be easy to edit and understand by anyone with out the need for programming experiance.

Find out more about phing and how to write custom tasks here:

http://www.phing.info/

***

## Project configuration

Each jira project should have a matching flow project configuration which defines the jira details, and any git settings for that project.

Project property files are located in `<flow checkout>/config`

Available properties:
 * project - Name of the project. Can only contain letters, numbers and - _ characters.
 * repo_name - The name of the repository.  For example in  the drupal repository https://github.com/fclimited/fcl-corporate/ the name is fcl-corporate.
 * base_branch - Which branch to base feature branches of normally master.
 * peer_testing_branch - Name of the testing branch normally develop.
 * stage_branch - The stage branch.
 * repo - Git url.  Eg git@github.com:fclimited/fcl-corporate.git
 * checkout_path - Absolute path to the project checkout.
 * code_standard - Available options: Drupal, PSR2, PSR1, Zend, Pear
 * extensions - Comma seperated list of phing files include.
 * commit_targets - Optional flow tasks that will be called before a commit is allowed.  This will normally be tasks like lint and phpunit.
 * daily_release - true|false - Set true if the project continually releases tickets. Set false if the project uses jira releases.
 * jira_project - Jira project key.  Found on the project page under key:, also show as the prefix for jira ticket urls.

Currently supported projects:
 * drupal-core
 * drupal-ctau
 * prodigy
 * alfred

## Adding your own Project

If your project is not covered in the current supported list its easy to add your own.

### flow create-project

Flow provides a task to create project files which will prompt you for the required values and save the file to the flow config path ready for use.

  $> flow create-project


### Manually creating a project

Copy an existing project file in `<flow checkout>/config` to a new file, using your project name as the name of the file with the extension .properties.

You will then be able to use `flow setup` with your new project name.

Please git add and commit the new file to share it with other developers.

***

# Installing Flow

Flow is installed with puppet but if you are not using vagrant or want to install manually use the following install methods.


### Clone project

	$> git clone git@github.com:fclimited/flow.git /home/vagrant/flow/

### Requirments
Flow needs php5-curl to access github and jira.
The package has been added to the puppet configuration but if you get errors install the package manually.

	$> sudo apt-get install php5-curl

### Add flow to your path

	$> ln -s ~/flow/flow ~/scripts/flow

***

## Setup Flow Project

Flow maintains a user configuration in ~/.flow/config.properties

Flow requests your github login but only uses it to request a oauth token.

If you ever need to change github accounts remove  ~/.flow/config.properties then run setup again and you will get an updated config and token.

	$> flow setup
		Enter project name: drupal-core|drupal-ctau|prodigy|alfred
	 	Enter github user name:
		Enter github pass word:
		Enter github user name:
		Enter github pass word:
	$> flow show

## Using flow

Flow tasks can be called using the task name.

	$> flow <task name>

Multiple tasks can called in order.  If anything fails the later tasks will not run.

	$> flow commit push

### Input

Flow works interactivley to prompt you for input so you don't need to remember command line arguments.

Input prompts can have default values which will be show in [] at the end of the prompt.

`Do you wish to continue? [y]`

You can hit enter to accept the default value or enter a custom value.

Input values do not accept multiple lines as enter will save the input.

If flow needs multi line input for long messages a vi text editor will be displayed.

### Show availalable tasks

This will show each task name with an included description.  Utility tasks are prefixed with a _ and should not be run directly.

	$> flow -l

Search for a task

	$> flow -l	 | grep <search>

***

# Available Tasks

***

## Development Stage: In Development

###  setup
_Developer_

Start a new project on your local machine.
This task will checkout the project in the path setup on the project properties.

	$> flow setup
	Enter project name: <enter one of the available project names eg fcl-corporate>

If your project does not yet exist use create-project first.

	$> flow create-project

### switch-project
_Developer_

This will update the update the flow project file to a diffrent project.

	$> rm ~/.flow/project
	$> flow setup

###  start-feature
_Developer_

Start a new feature branch for a jira ticket when you are ready to start work.

The branch will be created from **master**.

	$> git checkout --track -b <branch> <base branch>


### update
_Developer_

Update your local checkout with any changes from your feature branch and master.

Use this task when returning to a previously created ticket.

	$> git pull <remote> <branch>

### reset
_Developer_

Reset your local changes and revert back to the last commit.

	$> git reset --hard HEAD

###  checkout
_Developer_

Checkout your current feature branch.
This task is handy if you have checked out another branch for some reason and need to return to your active flow branch.

	$> git checkout <branch>


### commit
_Developer_

Commit your staged changes after passing any commit hooks on your project.

If you have any modified files flow will prompt you to stage each file separately.  You can stage files or ignore each file.
Only files added to git will be tested or staged.  Any new files you created that need to be included will need to be added first.   `git add <file>`

Check your project property file for the definition `commit_targets` to see what targets will be called before commiting.

The vim text editor will be opened to write your commit message.  It should include the jira issue number.
Use :wq to save and quit vim.

	$> flow lint phpunit <other_commit_hooks>
	$> git commit -m "<message>"

On php projects the standard commit hooks are lint, code-standard and phpunit.
If any of the hooks fail the commit will fail.

If you are commiting a an urgent hotfix you are able to ignore code standard and test errors and continue with the commit.
Linting errors can not be ignored as you have broken syntax.

Ensure that you only ignore errors when the fix is urgent.

### Ignoring when its not urgent.
![](paddlin.jpg)
### That's a paddlin'

### push

Push your commits on your feature branch to github.

This will update your local checkout with any changes from master and your current branch

	$> git push <remote> <branch>

### undo-push

Use this task if you want to remove the last commit on your branch from github.
This is useful if you accidentally push a commit on your branch or merge into your branch.

	$> git reset --hard HEAD~1
	$> git push <remote> <branch> --force

### use
_Developer_

Use an existing feature branch to code your changes against.
This is useful when you need to use code from another feature to complete your work.

If using this task you will not be able to release your feature until the used feature is released.

It is recommended to commit any working code before changing to another branch.

Internally this is checking out the other branch but not updating the Flow state.

	$> git checkout develop

### return
_Developer_

Use this task to return to the active feature branch after the use task has been used to develop against another branch.

It will stash your current changes and apply them back to the active feature branch.

	$> git stash save
	$> git checkout <current feature>
	$> git stash apply

### switch
_Developer_

Update Flow to use an existing feature branch.

	$> git checkout -b <branch> <remote>/<branch>

### code-standard
_Developer_

Check your changed uncommited files for code standard issues using the code standard defined in your current project.

Works with git status to check any modified files.  If you have previously commited a file it will not be tested.

If any errors are found you will be prompted to skip the errors which allows you to ignore code standard errors when committing.
Only use this ability when working on production hot fixes that require urgent action.

	$> git status --porcelain
	$> bin/phpcs --standard=<standard> <changed_file>

### code-standard-all
_Developer_

Check the entire project for code standard issues.

	$> bin/phpcs --standard=<standard> .

### lint
_Developer_

Check your changed uncommited files php syntax issues.

Works with git status check any modified files.

Lint errors will break the build so that you a commit will stop if any files have syntax errors.
Unlike the code-standard task lint errors can not be ignored.

	$> git status --porcelain
	$> php -l <changed_file>

### lint-all
_Developer_

Check the project for php syntax issues.

	$> php -l <each_file>

### review-feature
_Developer_

Review the commited code of your current feature.

This task shows gives you a github compare url which will compare your feature against the testing branch.

`https://github.com/fclimited/<project>/compare/master...<feature>`

Use this task before moving the ticket to peer testing.

	$> git diff <develop> <branch> --stat


***

## Development Stage: Peer Testing

### peer-feature
_Developer_

Push your feature to peer testing.
This task will merge your feature branch to the **develop** testing branch.

After this task assing the ticket for peer review.

### test-feature
_Peer Tester_

Use this task when given a ticket to peer test.

Your local checkout will be changed to the  **develop** testing branch which will have the feature already merged in ready for testing.

You will also get a github compare url to check code changes.

### approve-peer-test
_Peer Tester_

Approve a feature branch in peer testing.

Switch your checkout back to the previous feature.

After this task you should assign the ticket back to the developer and let them know what test cases you confirmed.

	$> git checkout <branch>

### reject-peer-test
_Peer Tester_

Reject a feature branch in peer testing.

Switch your checkout back to the previous feature.

After this task you should assign the ticket back to the developer and let them know what test cases you tested.
If there are code issues use github to attach comments to specific lines of code.

	$> git checkout <branch>

***

## Development Stage: Business Testing

### release-feature
_Developer_

Use this task when ready for business testing on your feature.

It will merge your **feature branch** into the **stage branch**.

	$> git checkout stage
	$> git pull <remote> stage
	$> git merge <feature_branch>
	if no clonflicts
	$> git push <remote> stage
	$> git checkout <feature_branch>

### tag-release

Create a git tag from the current **release branch**.

This task will pull the latest master changes into the release branch which may cause merge issues which you will need to resolve.

You will be prompted for the release name which will default to the release name of your last ticket.

Vim text editor will be displayed to enter a tag message which should include all jira tickets included and the publishing user.

```
Release <release name>.
 - #<ticket>
Published by : <github user>
```

Flow will create default message file for you and will include the last ticket.


	$> git checkout <release>
	$> git tag -a <tag_name> -m 'creating <release> tag'
	$> git push <remote> <tag_name>

***

## Development Stage: Business Approved

### publish-release
_Release manager_

This task will merge a release branch to to **master**.

Only use this task when the release has been business approved and ready for production.

After this task you will need to switch your production checkout the the release tag manually.

	$> git checkout <master>
	$> git merge <release>
	$> git push <remote> <master>

### remove-feature-local
_Release manager_ or

Remove the feature branch from local.
Only use when the branch has been pushed to production.

	$> git branch -d <branch>

### remove-feature-remote
_Release manager_ or

Remove the feature branch from github.
Only use when the branch has been pushed to production.

	$> git branch -d <branch>
	$> git push <remote> :<branch>


### remove-release-branch
_Release manager_

Remove a release branch from local and github.
Only use when the release has been pushed to production.

	$> git branch -d <branch>
	$> git push <remote> :<branch>


***

## General Tasks


### edit-props

Open the current feature property file for editing.

	$> vi /home/vagrant/.flow/<project>-feature


### edit-config

Open the flow config settings for editing

	$> vi /home/vagrant/.flow/config.properties

### version

Display the current flow version.

	$> flow version

### status

Display details about the current project, feature and git status.
Includes links to jira and github for the current feature.

	$> git status


### show

Display the current project details and flow version.

	$> flow version

***

## Flow Properties

The following properties can be configured using the edit-config command.

### sass_warn

Enable a reminder to suspend SASS/SCSS compilers before performing certain flow actions.


	$> flow edit-config

Append the following line to your config file.

```
	sass_warn=1
```

***

## Extending Flow

Flow aims to provide the common git workflow for all projects but if you need a custom task or to extend a flow task you can do that to.

### Flow extensions

Flow extensions are phing files which do custom tasks.  You can configure the extensions used in your project properties file as a comma separated list of extension files.

	extensions=ext/twig.xml,ext/phpunit.xml

You can also use extensions outside of flow which is useful if you want to maintain your extensions in your own project.

	extensions=/home/vagrant/docroot/custom-extension.xml

### Including flow

Phing allows build files to be imported which allows you to import all of flow into your project.

```xml
<project name="custom-project">
	<import file="/home/vagrant/flow/flow.xml"/>
	<target name="custom-task">
	  <echo>Custom project action</echo>
	</target>
</project>
```

### Calling flow tasks

You can also call flow tasks from your own project.

```xml
<project name="custom-project">
	<import file="/home/vagrant/flow/flow.xml"/>
	<target name="custom-setup" description="custom task to setup a project with composer">
	  <phing phingfile="/home/vagrant/flow/flow.xml" inheritRefs="true" target="setup" />
	  <!-- flow has now created the project folder and checked out the branch -->

	  <!-- make a custom directory -->
	  <mkdir dir="build"/>

	  <!-- install composer dependancies -->
	  <exec executable="php">
	    <arg value="composer.phar"/>
	    <arg value="update"/>
	  </exec>
	</target>
</project>
```

## Flow hooks

Hooks can be set in your config to define custom tasks to be called during flow actions.  This allows you change the behaviour of flow with out needing to create your own project xml file.

To use add a hook name to your project config followed by a comma separated list of tasks.  If any of the tasks tail the flow task will fail.

Example project.properties

    commit_targets=lint,phpunit,code-standard

Available hooks:

 * commit_targets - called during commit task after git confirms there is something to commit.

Use the extensions property to load custom extensions to make their tasks available as hooks.


## Local Admin Setup


Vhost configuration.


		<VirtualHost *:80>
			ServerAdmin webmaster@localhost
			ServerName localdev.flow
			DocumentRoot /home/vagrant/flow/www

			<Directory /home/vagrant/flow/www>
				Options Indexes FollowSymLinks MultiViews
				AllowOverride None
				Order allow,deny
				allow from all
			</Directory>

		</VirtualHost>


Edit /etc/apache2/envvars


		export APACHE_RUN_USER=vagrant
		export APACHE_RUN_GROUP=vagrant

Change ownership of apache run file.

		sudo chown vagrant.vagrant /run/apache2.pid

Apache restart		



***

## Troubleshooting

If you receive "unable to unlink old <file>" or "Permission denied" it means you have some files with incorrect permissions. 

  
      cd ~/docroot/web
      chmod ug+rw -R .
      chown vagrant.vagrant -R .  


***

## References

http://git-scm.com/

http://learn.github.com/p/index.html

http://gitref.org/

http://www.phing.info/

