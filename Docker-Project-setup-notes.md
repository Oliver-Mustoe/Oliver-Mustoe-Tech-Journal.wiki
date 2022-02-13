In this page I describe the steps I took to setup a PostgreSQL container database that is accessible via a PHP & Apache Web server container.

# Notes

## Basic Setup & Repository creation
First, on a Windows machine, I used Visual Studios to create the following files in a folder named "Code_for_docker"
* docker-compose.yml
* dockerproj_dirmaker.bash
* index.php
* SOURCES.txt

I populated each file with the following:

**docker-compose.yml** - The docker compose file for this project that performs some setup and downloads the needed images
IMAGE
**dockerproj_dirmaker.bahs** - A bash script that generates the directory structure that the project needs
IMAGE
**index.php** - A PHP file that will display results of the created PostgreSQL table in a webpage
IMAGE
**SOURCES.txt* - The sources used on the above code
IMAGE

I then created a repository in github (Sign in > Click the cat > Click the "New" button > Name it "Docker-Compose-Project" > Check the box asking to add a README) and added the code folder to it by clicking "Upload Files" > drag the folder into the section and click the green "Commit changes" button.


# Using GIT
I installed "git" on docker01 with the command:
* sudo apt install git-all
Then I used git to clone the created repository with the command:
* git clone https://github.com/Oliver-Mustoe/Docker-Project-Code.git
I moved the file "dockerproj_dirmaker.bash" to the home directory of my user (/home/olivermustoe), and ran it with the command:
* bash dockerproj_dirmaker.bash
4. I moved the file "docker-compose.yml" into the directory "dockerproject" (full path: /home/olivermustoe/dockerproject) and ran it with the command:
* 
## PostreSQL setup and testing

# Sources
https://github.com/zhao-lin-li/postgresql-with-docker-compose/blob/master/docker-compose.yml  

https://levelup.gitconnected.com/creating-and-filling-a-postgres-db-with-docker-compose-e1607f6f882f  

https://docs.docker.com/samples/wordpress/

https://codeburst.io/http-server-on-docker-with-https-7b5468f72874