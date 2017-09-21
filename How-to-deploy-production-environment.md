Follow below steps to properly configure the production environment

1. go to the repository page and download and extract the environment or clone the project.
2. open terminal and go to the cloned directory
3. Checkout the wanted version of the environment (Eg: git checkout php-7.0)
4. run the command docker-compose up -d
5. run docker ps and make sure all the containers are up and running.
6. Your web root will be /html directory and make sure to put your project in that folder.
