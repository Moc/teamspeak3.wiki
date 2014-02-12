The TeamSpeak3 plugin uses *zones*. This page will explain what they are, how you can use them, and how to add more of them. 

# What are *zones*? #
After you have installed the TeamSpeak3 plugin, you may notice that when entering the Menu Manager in the Admin Area of your e107 v2 installation, three new menus have been added: teamspeak3_viewer_zone1, teamspeak3_viewer_zone2 and teamspeak3_viewer_zone3. Each of these *zones* are areas in which can decide to display one or more TeamSpeak viewers. You could also say that each zone is sub-menu area. Each *zone* can display an unlimited number of TeamSpeak viewers. 

# How can you use *zones*? #
When [adding new servers](https://github.com/moc/teamspeak3/wiki/Adding-new-servers) you can choose in which *zone* you activate the server. You can always change the zone of each TeamSpeak server in your Admin Area, by editing the server. You can use *zones* to have multiple viewers shown in different menu areas on your website. 

Let's illustrate this by means of an example. Say you want display three TeamSpeak viewers, server A, B and C. You do not, however, want to display all of them in the same menu area. Say you want to display server A and B in menu area 3, while server C should show in menu area 5. 

First, you'll need to active the teamspeak3_viewer_zone1 menu in menu area 3, and teamspeak3_viewer_zone2 in menu area 5. Then, when adding (or editing) the TeamSpeak servers in your Admin area, set the *zone* of server A and B to 1, and the zone of the server C to 2. 
The TeamSpeak viewer of server A and B will now show in menu area 3, whereas Server C will show in menu area 5. 

# How to add more *zones*? #
By default, the plugin comes with three *zones*. You can however easily add more by following these steps:
* First copy the file `teamspeak3_viewer_zone1_menu.php` and rename it to `teamspeak3_viewer_zoneX_menu.php` (replace X with the next *zone* number, e.g. 4). This file is located in the plugin folder, by default: `e107_plugins/teamspeak3/`
* Then, edit the contents of the new file. On line 20 & 21 change this:
   ```php
   // Display TS3 servers in zone 1
    $viewer_class->viewer_zone('1'); 
    ```

    to

    ```php
   // Display TS3 servers in zone X
    $viewer_class->viewer_zone('X'); 
    ```

where X is the new *zone* number. 




