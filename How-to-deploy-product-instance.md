Prerequisites : 
  Properly configured production environment is needed to deploy an instance.

Follow these instructions to install a instance : 

1. Get a checkout from svn to html directory.
2. To get the named virtual hosts to work, add the project folder name to /etc/hosts file (127.0.0.1 folderName).
3. Access from your browser (https://folderName). If you have changed the default port configuration in prod_web container then you can access using htttps://folderName
4. Continue installation by installing system as normal way using web or cli installer. (you can have access to inside of prod_web_56 container by running the command docker exec -it prod_web_56 bash)