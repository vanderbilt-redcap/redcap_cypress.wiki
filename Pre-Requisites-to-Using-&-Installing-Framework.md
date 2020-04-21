# Overview

_**Please ensure that the following is true:**_

1. [Test Instance of REDCap accessible via HTTP](#1-test-instance-of-redcap-accessible-via-http)
2. [Git installed on your host machine](#2-git-installed-on-your-host-machine)
3. [NodeJS installed on your host machine (dependency to install the Cypress environment)](#3-nodejs-installed-on-your-host-machine-dependency-to-install-the-cypress-environment)
4. [Sed (Stream Editor) & MySQL CLI binaries installed on host machine](#4-sed-stream-editor--mysql-cli-binaries-installed-on-host-machine)

Detailed descriptions follow.

***

## **1. Test Instance of REDCap accessible via HTTP**

To work with this framework, you'll need a running, local TEST instance of REDCap.  

_Please do **NOT** use your DEVELOPMENT instance of REDCap because this framework depends upon being able to setup and teardown your TEST database._

You may use any method you want to setup and configure a REDCap TEST instance.  

However, the easiest way to get a TEST instance of REDCap is likely to spin up a DOCKER container on your local host machine.


***


  ### **Docker Installation Packages**

  You will need Docker running on your operating system in order to run Docker containers on your machine.  Please download one of the following depending upon your system's operating system.


***

  **MacOSX**

  _Docker for Mac is known to run on OSX >= 10.12._

  [https://download.docker.com/mac/stable/Docker.dmg ](https://download.docker.com/mac/stable/Docker.dmg )


***

  **Windows**

  * **Windows 10 Pro**

  _Docker for Windows is known to run on Windows 10 Pro 64-bit / 1809 / 17763.678._

  [https://download.docker.com/win/stable/Docker%20for%20Windows%20Installer.exe](https://download.docker.com/win/stable/Docker%20for%20Windows%20Installer.exe)

   * **Windows 10 Home**

   _Docker Toolbox for Windows is an alternative option if you are running Windows 10 Home Edition.  You might have to hunt a bit for a release that works well on your system._

   [https://github.com/docker/toolbox/releases](https://github.com/docker/toolbox/releases)

   **Note:** Many of the Windows Docker installations require CPU virtualization flags (such as Vtx) to be enabled.  This may necessitate changing BIOS configurations.

***

### **Docker Container Configurations**

You will additionally need a Docker repository that contains a configuration file to setup and tear down your local TEST environment.  Please download one of the following.


***

**REDCap Docker Compose** by Andy Martin

https://github.com/123andy/redcap-docker-compose

Features automated, step-by-step installation process to install REDCap.

***

**REDCap Docker** by Adam De Fouw

https://github.com/aldefouw/redcap_docker

A barebones Docker container that features tmpfs database configuration for fast testing.

***

## How to Start Docker Container

After you download one of these repositories and make sure that the docker-compose.yml file settings are correct, you can issue the following command:

```
docker-compose up
````

This command will spin up the container(s) that are defined within the repository.  Please note that if you'd like to daemonize your environment, you can issue a -d switch, as shown below:

 ```
docker-compose up -d
````

***

## **2. Git installed on your host machine**

In order to contribute to the repository, please have a running local copy of Git installed.

[https://git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

Git will allow you to contribute commits to the codebase.  Although a Git tutorial is outside the scope of this documentation, learning Git is a useful skill for software developers and dev ops professionals alike.

If you are used to a GUI, you might consider downloading the GitHub Desktop application which is a visual companion for Git.

[Download GitHub Desktop for Mac](https://central.github.com/deployments/desktop/desktop/latest/darwin)

[Download GitHub Desktop for Windows](https://central.github.com/deployments/desktop/desktop/latest/win32)

***

## **3. NodeJS installed on your host machine (dependency to install the Cypress environment)**

The Cypress environment is installed using the NPM package manager.  You will need NodeJS installed on your machine in order to install all of the Cypress dependencies.

Although there are several ways to download NodeJS through various package managers (which you are welcome to use if you prefer), below is a link to the standard installation method:

[https://nodejs.org/en/download/](https://nodejs.org/en/download/)

***

## **4. Sed (Stream Editor) & MySQL CLI binaries installed on host machine**

Sed is used for Regular Expression matching against your database and is heavily involved in the database seeding process.  

MySQL CLI is used to import the SQL files into your TEST database.  

Both MySQL CLI & Sed need to be installed and available in your $PATH in order for the REDCap Cypress Test Framework to function correctly.

If you have a non-standard path for MySQL (or MySQL CLI isn't part of your system $PATH), you can point the REDCap Cypress test framework to your MySQL CLI binary by configuring the following object in **cypress.env.json**:

```
{ "mysql" : { path: "path/to/alternative/mysql/cli/here" } }
```

You can also use your Docker container's MySQL CLI, if it exists.  Be aware, however, that the names of your containers can change when you run your containers through a docker-compose command.

For example, assume your MySQL CLI path provided is the following:

```
  "mysql": {
    "host": "127.0.0.1",
    "path": "'docker exec -i db_container_name mysql'",
    "port": "3400",
    "db_name": "redcap",
    "db_user": "root",
    "db_pass": "root"
  }
```
Please make note of the single quotes surrounding the Docker path name.  You need the single quotes around the command so that it is parsed as one argument for the command-line shell script**

**NOTE: If your container name ever changes, the framework will be unable to execute MySQL CLI commands and your tests will fail because seeds were not injected**.  You can change the path to reflect the new container name.

However, since the stability of Docker container names can be low, we highly recommend simply installing MySQL CLI on your host machine instead so that you can simply point to the MySQL path and be done with it.

## **MacOSX**

MacOSX typically has Sed and MySQL CLI binaries available by default.  If not, you can use a package manager such a Homebrew to install them.

## **Windows**

For Windows Machines, it's recommended that you use the **Chocolatey** package manager to download and install **Sed & MySQL CLI**.

Please note that these binaries also need to be available in your OS environment $PATH.

## **Chocolatey**

**Installation Script**

```
PowerShell.exe -Command "Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))"
```

The above one-liner will typically work to install Chocolatey package manager. 

If it does not, please view the installation documentation here:

https://chocolatey.org/docs/installation


## **Installing MySQL and Sed using Chocolatey**

```
choco install mysql-cli
choco install sed
```

Typically, Chocolatey will add these binaries into your $PATH automatically.

However, in case you need to build Chocolatey from source, you can add in these paths to the system $PATH manually. (You do so by navigating to "Advanced System Settings" > "Environment Variables" in the Advanced tab of the System Properties window. These utilities need to be a part of your path because these two binaries are used in the database seeding process.)



## **Chocolatey Installation Failing?**

If Chocolatey Installations fail, you can try older versions by downloading the source:

https://github.com/chocolatey/choco



Then you can build on the local system by downloading the repo and running the following:

```
C:\path\to\download\choco\build.bat
```


From there, you need to point chocolatey executables appropriately through Environment Variables on the system.



Advanced System Settings → Environment Variables



ChocolateyLastPathUpdate → Current Timestamp

ChocolateyInstall → This is the path where the build install files are located.  It would be inside \choco\build_output\chocolatey\ ...



Also need to add the ChocolatelyInstall path to the system PATH.


Also  \choco\build_output\chocolatey\bin\ to the system PATH.


***

If you have completed installing / configuring all of the pre-requisites, please proceed to [Installing the Cypress Framework](https://github.com/aldefouw/redcap_cypress/wiki/Installing-the-Cypress-Framework).
