### (!) what's below is unsafe, don't do it !


## **Linux:**<br/>
1. Go to the terminal.<br/>
2. Switch current folder to web server folder:<br/>
```cd /var/www```<br/>
3. Change owner of OpenLabyrinth folder:<br/>
```sudo chown -R www-data /var/www/**your_folder_with_openlabyrinth**```
4. If step 3 does not help then you need to change the files permissions. The easiest way is to do the all Open-Labyrinth folder writable:<br/>
```sudo chmod -R 777 /var/www/**your_folder_with_openlabyrinth**```<br/>
5. But if you want to protect your instance of Open-Labyrinth check the list of "Access to file system objects" in "Pre-installation check" and run the command for each file or folder separately:<br/>
```sudo chmod -R 777 /var/www/**your_folder_with_openlabyrinth**/**path_to_the_file_or_folder_from_list**```<br/>

## **Mac OS X:**<br/>
1. Go to the terminal.
2. Switch current folder to web server folder.<br/>
```cd /Applications/MAMP/```
4. Change the file permissions. The easiest way is to do the all Open-Labyrinth folder writable:<br/>
```sudo chmod -R 777 /Applications/MAMP/**your_folder_with_openlabyrinth**```<br/>
5. But if you want to protect your instance of Open-Labyrinth, check the list of "Access to file system objects" in "Pre-installation check" and run the command for each file or folder separately:<br/>
```sudo chmod -R 777 /Applications/MAMP/**your_folder_with_openlabyrinth**/**path_to_the_file_or_folder_from_list**```<br/>