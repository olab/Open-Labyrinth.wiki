## **Using GitHub**<br/>
If you clone OpenLabyrinth to the web-server folder using GitHub, then follow the next steps:<br/>
1) Connect to your server using the user name that has root access.<br/>
<br/>
2) Make a backup of the Open-Labyrinth directory (just in case):<br/>
```sudo cp -rp /var/www/Open-Labyrinth /var/www/Open-Labyrinth.20130808```<br/>
<br/>
3) Change directory to OpenLabyrinth instance. For example:<br/>
```cd /var/www/Open-Labyrinth```<br/>
<br/>
4) If this is the production server, and you're following the suggested branching model make sure you're on the master branch:<br/>
```sudo git branch```<br/>
You should see an asterisk beside master if you're on the master branch.<br/>
```* master```<br/>
<br/>
5) Also make sure that that the Git filemode option is disabled in the configuration or just run this command:<br/>
```sudo git config core.filemode false```<br/>
<br/>
6) Do the upgrade to the file system. Run GitHub command:<br/>
```sudo git pull```<br/>
<br/>
**Note:**<br/>
If you have the following error (```error: Your local changes.... Aborting```) after running GitHub command, then run command <br/> ```sudo git stash save```.<br/>
After that repeat step 5.<br/>
<br/>
7) To update the database just open the next URL in a web browser :<br/>
_http://PATH_TO_YOUR_OPENLABYRINTH/updateDatabase_<br/>
<br/>
If you are not authorized in OpenLabyrinth, you will be redirected to the login page. After you have completed the authorization, you will be redirected to the update module.<br/>
<br/>
8) After successful update of the database you will see the next message:<br/>
_"Database has been successfully updated"_<br/>
<br/>
If update package does not include any updates to the database, you will see the next message:<br/>
_"New updates to the database were not found"_<br/>
<br/>
If you come across the error in folder permissions, then read the next page: [How do I make files and folders writable for the web server?](https://github.com/olab/Open-Labyrinth/wiki/How-do-I-make-files-and-folders-writable-for-the-web-server%3F)
<br/>

## **Update manually (for advanced users)**<br/>

If you clone OpenLabyrinth not to the web-server folder and then manually copy folder "www" to your web-server folder, then follow the next steps:<br/>
<br/>
1) Open the folder which contains OpenLabyrinth from GitHub.<br/>
<br/>
2) Run GitHub command:<br/>
```git pull```<br/>
<br/>
3) Copy all folders and files from "www" folder to folder on your web-server except the next folders and files:<br/><br/>
_Folders:_<br/>
-installation<br/>
-application/config (copy only new files, don't replace old one)<br/>
<br/>
_Files:_<br/>
-install.php<br/>
-application/bootstrap.php<br/>
<br/>
<p></p>
4) To update the database just open the next URL in a web browser:<br/>
_http://PATH_TO_YOUR_OPENLABYRINTH/updateDatabase_<br/>
<br/>
If you aren't authorized in OpenLabyrinth, you will be redirected to the login page. After you have completed the authorization in OpenLabyrinth, you will be redirected to the update module.<br/>
<br/>
5) After successful update of the database you will see the next message:<br/>
_"Database has been successfully updated"_<br/>
<br/>
If update package does not include any updates to the database, you will see the next message:<br/>
_"New updates to the database were not found"_<br/>
<br/>
If you come across the error in folder permissions, then read the next page: [How do I make files and folders writable for the web server?](https://github.com/olab/Open-Labyrinth/wiki/How-do-I-make-files-and-folders-writable-for-the-web-server%3F)
