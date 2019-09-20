
# **Pre-Requisites**


The following are pre-requisites you'll need before using this framework.


***

**1. Test Instance of REDCap running on HTTP**

To work with this framework, you'll need a running, local TEST instance of REDCap.  

_Please do **NOT** use your DEVELOPMENT instance of REDCap because this framework depends upon being able to setup and teardown your TEST database._

You may use any method you want to have a local REDCap TEST instance.  However, the easiest way to get a TEST instance of REDCap is likely to spin up a DOCKER container.


***

**2. Git**

In order to contribute to the repository, please have a running local copy of Git installed.


***

**3. NodeJS**

The Cypress environment is installed using the NPM package manager.  You will need NodeJS installed on your machine in order to install of the Cypress dependencies.


***

**4. Sed & MySQL CLI binaries**

Sed is used for Regular Expression matching against your database and is heavily involved in the database seeding process.  MySQL CLI is used to import the SQL files into your TEST database.  


MacOSX typically has Sed binaries available by default.  

For Windows Machines, it's recommended that you use the Chocolatey package manager to download and install Sed & MySQL CLI.

Please note that these binaries also need to be available in your OS environment $PATH.