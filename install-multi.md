It is interesting to use one installation of ManiaLive for multiple servers. This allows you to share the global configuration and to update the servers faster. Some configurations are server specific and can’t be shared, the match settings name for exemple, you can’t have 2 servers writing the same match settings, or use the same settings for the dedimania connection. 
But many settings stays the same, the list of plugins, visual modifications and so on. 

Manialive allows you to do this quite easily, first of all you need to stop to use the default
```
./run
```
command as it doesen’t support what we are going to do. Instead create a new file named run1.sh or run1.bat on windows. 
Once we are finished this will run the first server. 

Put the fallowing code in the file and replace the port by the port of your first server : 
```
php bootstrapper.php --rpcport=5001 --manialive_cfg=config1.ini
```
If you are on windows you should also replace php by the fill path to the php executable. 

Create one of those for each of your servers running on a different xmlrpc port

Once that is done you just need to compy your config.ini and have one for each of your servers. 

This should allow you to have a nice configuration for all your servers, 