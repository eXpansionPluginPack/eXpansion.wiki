Admin groups is a plugin that will intercept all admin commands in order to check if a user has required privileges to use that command. 
The plug-in will also allow you to manage all your admins and their permissions easily. You don't need to modify complicated config files or commands you just use it like you would use any other desktop application. 

To be able to use this you first need to be admin yourself, the easiest way to do this is to add yourself to the admin list of **manialive **itself. Just add this line in the config : 
``` 
manialive.admins[] = 'your login'
```

Once an admin just start manialive and join your server. You may acces the admin groups window with 
**right click** anywhere on the screen
![](https://raw.githubusercontent.com/eXpansionPluginPack/eXpansion/959b9ba790e836c72bcd8890cb65454a598bfa38/Gui/Gfx/wikicontent/096/Menu.jpg)

Select **Server Main** in the menu
![](https://raw.githubusercontent.com/eXpansionPluginPack/eXpansion/959b9ba790e836c72bcd8890cb65454a598bfa38/Gui/Gfx/wikicontent/096/ServerMain.jpg)
Now click on Admin Groups : 

![](https://raw.githubusercontent.com/eXpansionPluginPack/eXpansion/959b9ba790e836c72bcd8890cb65454a598bfa38/Gui/Gfx/wikicontent/096/AdminGroups.jpg)

or use the fallowing command : 
```
/admin groups
```

On the **Admin Groups page** you can see a list of different Admin Groups. **Master Admin** group can't be deleted, it is the group that has all the permissions, and the group where all ManiaLive admins are automatically added. 

## Adding Admins
Just click on **Players** on the **Admin Groups page** of the group into which you want to add a player. 
A new page with the player list will appear. Write the login of the user on the input box on top and press **Add**. 

Add Player Image

You have added an Admin to that group. It should appear in the list below. If the player is connected to the server you might also just click on select and select him in the new window that opens

## Adding Groups 
On **Admin Groups page** just fill up the input bow on top with the name of the group and then click on **Add**. 

Add Group Image

You have created a new group. New groups has no permissions by default. 

## Inheriting permissions 
Let's know say you want to create a new group [i]VIP Members[/i] to whom you want to give the same permissions as a [i]Operator[/i]. You may redefine the permissions manually of use the inheritance. 
On the **Admin Groups page** click on **Inheritance **of the [i]VIP Members[/i] group you have created. It will open a new window. On this window just search for the [i]Operator [/i]group and check the checkbox. 

Group Inherit Image

You can now close the window it is done, the group will inherit the permissions of the other group.

## Changing permissions 
After a while you have observed that the [i]VIP Members[/i] abuses their right to mute people; you would like to remove this permission from them. 
On the **Admin Groups page** click on permissions of [i]VIP Members[/i]. Search for the player mute permission. First remove the check on the **inherit **checkbox then be sure the **permission **checkbox is unchecked. 

Group permissions Image

You are done. All other permissions will still be inherited by Operator group but not the player mute permission. 

[h1]Configuration options[/h1]

this plugin will generate automatically admins configuration file at ```config\<serverlogin>_admins.ini<```
please don't edit it manually.

You may change this path in your server configuration page and share multiple setting between servers