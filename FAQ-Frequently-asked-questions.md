This page answers some of the Frequently Asked Questions (FAQ) about the TeamSpeak3 plugin. 

### I get the following error, why?: ###
```Error (ID3331): 
flood ban```

This means that the TeamSpeak server has banned the webserver IP as a result of *flood protection*. To prevent this from happening, read the following information about [ServerQuery, Caching & Whitelisting](https://github.com/moc/teamspeak3/wiki/Important-information#wiki-serverquery-caching--whitelisting)

```Error (ID: 111): Connection refused```

This means that the your website (or the webserver your website is located on, to be precise), is unable to connect to the TeamSpeak server. Your webhosting provider may have limited the outgoing connections. In this case, your website is not allowed to connect to the TeamSpeak server. This is a server configuration issue. Please consult with your webhosting provider to fix this. 


