## **Linux:**<br/>
To make .htaccess files work as expected, you need to edit this file: <br/>
``` /etc/apache2/sites-available/default ``` <br/>
In terminal run next command:<br/>
```sudo gedit /etc/apache2/sites-available/default``` <br/>
OR<br/>
```sudo vi /etc/apache2/sites-available/default``` <br/>
<br/>
Look for a section that looks like this: <br/>
```<Directory /var/www/>``` <br/>
   ```Options Indexes FollowSymLinks MultiViews``` <br/>
   ```AllowOverride None``` <br/>
   ```Order allow,deny``` <br/>
   ```allow from all``` <br/>
   ```# Uncomment this directive if you want to see apache2's``` <br/>
   ```# default start page (in /apache2-default) when you go to /``` <br/>
   ```#RedirectMatch ^/$ /apache2-default/``` <br/>
```</Directory>``` <br/>
You need to modify the line containing ```AllowOverride None``` to read ```AllowOverride All```. This tells Apache that it's okay to allow .htaccess files to over-ride previous directives. You must reload Apache before this change will have an effect: <br/>
```sudo /etc/init.d/apache2 reload``` <br/>

## **Mac OS X:**<br/>
1. Open the file ```httpd.conf``` located in ```/Applications/MAMP/conf/apache``` in a text editor of your choice (either TextEdit or BBEdit will do). <br/>
2. Navigate to the end of that file and check if next line exists: <br/>
```Include /Applications/MAMP/conf/apache/vhosts.conf``` <br/>
If not exist skip step 3. <br/>
3. Open file ```/Applications/MAMP/conf/apache/vhosts.conf``` <br/>
4. In file ```vhosts.conf``` OR ```httpd.conf``` find next lines of code: <br/>
```ServerName localhost``` <br/>
```DocumentRoot /Applications/MAMP/htdocs/``` <br/>
```Options Indexes FollowSymLinks MultiViews``` <br/>
```AllowOverride None``` <br/>
```Order allow,deny``` <br/>
```Allow from all``` <br/>
You need to modify the line containing ```AllowOverride None``` to read ```AllowOverride All```. This tells MAMP that it's okay to allow .htaccess files to over-ride previous directives. You must reload MAMP before this change will have an effect.