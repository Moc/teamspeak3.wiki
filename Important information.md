# Important information #

Please read through this information carefully to ensure proper functionality of the TeamSpeak 3 plugin. 

## Requirements ##
* e107 v2.x (latest)
* PHP 5.3+
* Willingness to read the documentation ;)

**To be clear**: e107 v1.x (or prior) is not supported, nor is any PHP version prior to PHP 5.3! 

If your website is running on anything lower than PHP 5.3.0,  you are over  **FOUR YEARS  behind on schedule!** PHP 5.3.0 was released on the 30th of June 2009, do something!

##  ServerQuery, caching & whitelisting the webserver IP ##
This plugin uses the TeamSpeak ServerQuery functionality to retrieve information (such as channel info, active clients, etc.) about your TeamSpeak server. This information is then displayed in for example the viewer menu's. 

The ServerQuery functionality sends an information request to your TeamSpeak3 server everytime you load a page on your website (assuming you have activated one or more teamspeak viewer menu's). This means that on a busy website, the plugin sends out many requests to your TeamSpeak server. 

As a protective security measure, the TeamSpeak server will only allow a certain number of requests in a specific time period (this is called *Flood protection*). After this limit has been reached, it will block further requests and ban the IP address of the one sending out this information requests. 

To limit the chance of this happening, this plugin uses *caching*. The caching functionality saves a copy of recently accessed data (in this case, the information about your TeamSpeak server). Instead of sending out another information request to your TeamSpeak server, the plugin shows you a copy of the previously gathered information, for a specific period of time (the *caching period*). This has the downside that the information as displayed by the TeamSpeak viewer is not always updated in real-time, and may therefore contain information that is outdated (e.g. showing a client in a channel who has already left the server). 

Unfortunately, *caching* does not offer a complete solution here. Therefore, to use this plugin, it is strongly recommended to **whitelist your webserver IP**. This means that your TeamSpeak server will allow unlimited information requests from your website, without banning the IP address. 

*TODO: add how-to whitelist webserver IP* 

