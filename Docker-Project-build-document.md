In this page I describe the steps I took to setup a PostgreSQL container database that's contents are displayed on a webpage via a PHP & Apache Web server container.

# Code/Github setup
First, on a Windows machine, I used Visual Studios to create the following files in a folder named "Code_for_docker_project"  
* docker-compose.yml  
* dockerproj_dirmaker.bash  
* index.php  
* SOURCES.txt  
* Dockerfile
* class_to_table.sql
* postgresql_apache_setup.bash  
* DockerProjectRunner.bash

I populated each file with the following:  
(Some comments might be cut out of the screenshot, GitHub links included with the files.)

**[docker-compose.yml](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SYS265/Code_for_docker_project/docker-compose.yml)** - The docker compose file for this project that performs some setup and downloads/builds the needed images.  
![1](https://user-images.githubusercontent.com/71083461/154583469-28fa1698-2015-4262-ae89-5a27b5830133.png)  

**[dockerproj_dirmaker.bash](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SYS265/Code_for_docker_project/dockerproj_dirmaker.bash)** - A bash script that generates the directory structure that the project needs and copies all needed files to it.  
![2](https://user-images.githubusercontent.com/71083461/154583471-33880cec-a710-4d6f-b2e9-f0eeef393fb6.png)  

**[index.php](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SYS265/Code_for_docker_project/index.php)** - A PHP file that will display results of the created PostgreSQL table in a webpage.  
![3](https://user-images.githubusercontent.com/71083461/154583472-b1ec8e31-7106-49d5-91e2-19fe318c1a51.png)  

**[SOURCES.txt](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SYS265/Code_for_docker_project/SOURCES.txt)** - The sources used on the above code (no image since this step is a formality not essential to the project working as intended)  

**[Dockerfile](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SYS265/Code_for_docker_project/Dockerfile)** - A Dockerfile that takes the php-apache image that I need and performs installation of needed extension for "index.php" to work when built in the docker-compose file.  
![4](https://user-images.githubusercontent.com/71083461/154583473-685593ec-17b2-4fa6-892f-520f77b6d7b3.png)  

**[class_to_table.sql](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SYS265/Code_for_docker_project/class_to_table.sql)** - A sql file that connects to the created database, creates a table with the needed sections, and inserts some data in to the table.  
![5](https://user-images.githubusercontent.com/71083461/154583474-911cbe36-1c6d-4948-8545-24935dcebf3a.png)  

**[postgresql_apache_setup.bash](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SYS265/Code_for_docker_project/postgresql_apache_setup.bash)** - A bash file that creates a network for the two containers to function in, connects them to it, runs a .sql file against the database which creates a table with data, copy needed file to mapped web server directory, open the needed port.  
![6](https://user-images.githubusercontent.com/71083461/154583476-1ec60000-d48e-407c-a7ff-98a1634c2d7d.png)  

**[DockerProjectRunner](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SYS265/Code_for_docker_project/DockerProjectRunner.bash)** - A bash file that runs other bash files in the project, completing the project in a single script.  
![7](https://user-images.githubusercontent.com/71083461/154769439-32feb646-4470-414a-84ed-45a2657a7d05.png)  

I stored the code folder in a folder called "SYS265", then added the code to my repository by going to the code section > clicking "Upload Files" > drag the folder into the section and click the green "Commit changes" button.  

# Manual install and setup on docker01 NEEDS TO BE UPDATED
(**NOTE:** What each file does is described above.)  

I first installed "git" on docker01 with the command:
* sudo apt install git-all  

Then I used git to clone the created repository with the command:
* git clone https://github.com/Oliver-Mustoe/Docker-Project-Code.git  

I then ran the file "dockerproj_dirmaker.bash" with the command:  
* bash dockerproj_dirmaker.bash  

I then navigated to the newly created directory structure (~/dockerproject) and ran the "docker-compose" file with the command:  
* docker-compose up -d  

I checked here that the containers were working with the command "docker ps" (which I saw two containers running.)  

Then I ran the file "postgresql_apache_setup.bash" with the command:
* bash postgresql_apache_setup.bash

After this I was able to open up a browser, navigate to "docker01-oliver:1492" and was greeted with the following web page:  
![7](https://user-images.githubusercontent.com/71083461/154541886-c15b974b-2600-4e51-8f66-f993f3eafcd6.png)  

# Automatic install and setup on docker01
(**NOTE:** What each file does is described above.)  

I first installed "git" on docker01 with the command:
* sudo apt install git-all  

Then I used git to clone the created repository with the command:
* git clone https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal.git  

I then moved into the directory Oliver-Mustoe-Tech-Journal > then SYS265 > then Code_for_docker_project then ran the file "DockerProjectRunner.bash" with the command:  
* bash DockerProjectRunner.bash  

After this I was able to open up a browser, navigate to "docker01-oliver:8008" and was greeted with the following web page:
  

# Sources
https://github.com/zhao-lin-li/postgresql-with-docker-compose/blob/master/docker-compose.yml   

https://levelup.gitconnected.com/creating-and-filling-a-postgres-db-with-docker-compose-e1607f6f882f   

https://docs.docker.com/samples/wordpress/   

https://codeburst.io/http-server-on-docker-with-https-7b5468f72874   

https://zhao-li.medium.com/getting-started-with-postgresql-using-docker-compose-34d6b808c47c   

https://zetcode.com/db/postgresqlphp/read/   

https://www.php.net/manual/en/pgsql.examples-basic.php   

https://www.guru99.com/create-drop-table-postgresql.html  
f
https://docs.opennms.com/horizon/29/deployment/core/getting-started.html   

https://www.tutorialworks.com/container-networking/#:~:text=To%20allow%20two%20Docker%20containers,tables%20on%20your%20operating%20system.   

https://forums.docker.com/t/send-commands-to-container/44385   

https://stackoverflow.com/questions/48692741/how-can-i-make-all-line-endings-eols-in-all-files-in-visual-studio-code-unix  

https://docs.docker.com/engine/reference/commandline/network_rm/  

https://stackoverflow.com/questions/34688465/how-do-i-run-a-sql-file-of-inserts-through-docker-run   

https://gist.github.com/ben-albon/3c33628662dcd4120bf4   

https://benpetering.com/posts/2020/10/25/php-and-postgres-with-docker.html   

https://docs.docker.com/compose/gettingstarted/  

https://www.w3schools.com/sql/sql_insert.asp  

http://joshualande.com/create-tables-sql  

https://stackoverflow.com/questions/12410695/new-line-n-in-php-is-not-working  

https://www.geeksforgeeks.org/php-nl2br-function/#:~:text=The%20nl2br()%20is%20an,using%20any%20of%20the%20following.  
