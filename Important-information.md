Please read through this information carefully to ensure proper functionality of the TeamSpeak 3 plugin. 

## Requirements ##
* e107 v2.x (latest)
* PHP 5.3+
* Willingness to read the documentation ;)

**To be clear**: e107 v1.x (or prior) is not supported, nor is any PHP version prior to PHP 5.3! 

If your website is running on anything lower than PHP 5.3.0,  you are over  **FIVE YEARS  behind on schedule!** PHP 5.3.0 was released on the 30th of June 2009, do something!

##  ServerQuery, Caching & Whitelisting ##
### ServerQuery ###
This plugin uses the TeamSpeak ServerQuery functionality to retrieve information such as channels and current active clients on your TeamSpeak server. This information is then displayed in for example the viewer menus. 

The ServerQuery functionality sends an information request to your TeamSpeak3 server everytime you load a page on your website (assuming you have activated one or more teamspeak viewer menus). This means that on a busy website, the plugin sends out many requests to your TeamSpeak server. 

As a protective security measure, the TeamSpeak server will only allow a certain number of requests in a specific time period (this is called *Flood protection*). After this limit has been reached, it will block further requests and ban the IP address of the one sending out these information requests. 

### Caching ###
To limit the chances of your website getting blocked by your TeamSpeak server, this plugin uses *caching*. The caching functionality saves a copy of recently accessed data (in this case, the information about your TeamSpeak server). Instead of sending out another information request to your TeamSpeak server, the plugin shows you the copy of the previously gathered information, for a specific period of time (the *caching period*). This has the downside that the information as displayed by the TeamSpeak viewer is not always updated in real-time, and may therefore contain information that is outdated (e.g. showing a client in a channel who has already left the server). A solution to this is to *whitelist the webserver IP address*.

### Whitelisting the webserver IP address ###
Unfortunately, *caching* does not offer a complete solution here. It will decrease the chances of your IP getting blocked but as a downside it will display outdated information. Therefore, when using this plugin, **it is strongly recommended to whitelist your webserver IP**. This means that your TeamSpeak server will allow unlimited information requests from your website, without banning the IP address. 

How to whitelist your webserver IP address:
* First, find the IP address of your website. The easiest way to do so is by using an online service (Use Google and search for something like 'website IP address', enter your website URL and it should return the IP address of your website). 

If you are hosting your own TeamSpeak3 server:
* Add your website IP address to the whitelist.txt file in the TeamSpeak3 installation folder. 
* Restart your TeamSpeak3 server

If you are using a third-party to host your TeamSpeak3 server:
* Consult with your hosting provider how to add an IP address to their whitelist.