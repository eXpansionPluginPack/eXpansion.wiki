#Widget Positioning
We allow the position of nearly all widgets to be configured by the server admin, but it is important to note that the configuration of the player is the first choice that will be made and that this configuration is global for all eXpansion servers running the same version. 
It is also important to understand that even through the user might not have customized his widgets their position are stored in their game, so once he rejoins your server if you change the positions of the widgets he will need to reset his hud to see the positions you have set up unless you enforce your positions. 

## Introduction
### Intelligent Positioning
There is a few ways to go around this, first of them is > gamemode/title or the > script name. You can define positions for a particular Title or be more precise and define positions for a gamemode/title. SO if you are using a custom script you are sure your players will see the new positions you have set up.

### Disabling Custom Hud
The second way around is to disable custom hud positions, twhen you do this, the player won’t be able to hide or move the widgets whatever setting he did on other servers will still be stored but they will be ignored to use your settings. It is interesting to activate the setting while positionning the widgets in order not to have to reset your own hud setting everytime you make a change in the settings. 

Disabling custom huds is done with disable hud setting in the eXpansion setting page in the Look & Feel tab. 

### Who needs to position widgets
Briefly there can be 2 usage to using this positioning system; you are playing on a game mode title for which eXpansion wasn’t set up for, so you define better positions. This is the case for ShootMania for exemple for which positions has only been defined for the title and no particularity was defined for gamemodes. 
The second usage is if you deactivate the custom huds, then you can show to the players the hud you wish set up as you wish. 

## Changing the positions
So how to set up the widgets? Well you will to id in the config.ini , you will need to use the fallowing syntax
```
\ManiaLivePlugins\eXpansion\Gui\Widgets.WidgetNameCamelCase_varName["title or gamemode"]= "value"
```

We can chnage the DonatePanel's posX by just adding this code
```
\ManiaLivePlugins\eXpansion\Gui\Widgets.DonatePanel_posX["default"] = 0
```

When the settings are searched for a widget first the **script name **will be checked, then the **gamemode**, and last the **game title**. Note that scripts like `TimeAttack.Script.txt` will automatically work as the legacy TimeAttack script mode. If you precise the script name you will overide the previous setting.  
All widgets has at least 2 var name, posX and posY.  here is the list of all widgets with their name and their name in CamelCase: 
* DedimaniaPanel
* LocalRecordsPanel
* LiveRankingsPanel
* SkipandResButtons
* NextMap
* CurrentMapWidget
* MapRatingsWidget
* ManiaExchangePanel
* FaqWidget
* DonatePanel
* AdminPanel
* PersonalChatWidget

Some widget has ofcourse more then just 2 variables, records widget for exemple has nbElement and nbFirstElement here is the list of all the other variables for other widgets. 

### Variables
#### autoCloseTimeout
Is used by all the tray wideyts it indicates the amount of time they should say visible

Widgets using it are
* ManiaExchangePanel
* FaqWidget
* DonatePanel
* AdminPanel
* PersonalChatWidget

#### nbFields
Is used by the record widget, it allows you to set up the total number of records the widget should show
* DedimaniaPanel
* LocalRecordsPanel
* LiveRankingsPanel

#### nbFirstFields
Like the previous setting, but will allow to set up the constant number of top players that needs to be shown in those widgets. 
* DedimaniaPanel
* LocalRecordsPanel
* LiveRankingsPanel

#### Example Title, Game mode & script
* 1, 2 : for legacy modes and their script equivalent
* TimeAttack.Script.txt : For just script mode time attack
* TMStadium : For stadium mode