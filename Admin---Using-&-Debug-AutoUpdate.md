One of eXpansions greatest abilities is auto update. There has been other controllers capable of auto updating before but they all downloaded a zip file and extract it. This techniques has 2 drawbacks : 
* You need to check if the file downloaded is correct, there might be an error in it(wrong download ...) 
* If you delete a file, extracting the zip wouldn't remove the file, and this might affect how the program works. 

Our solution is to use git, git is a versioning tool we use to work as a team. But git also allows the creation of different "versions" of the project. This way we can work on fixing stuff on the main realese while developping new stuff and put all together in a few seconds. 
The advante of using git to keep your system up to date is numerous : 
* It is fast, it will only download changes
* It will delete files 
* You can switch versions with ease
* It will check integrity of files

## Installing git
First of all, git isnt' a program running in the background slowing down your server, it is a program that starts and stops, it only runs during the update process. 

### Installing on Linux
Is incredibely easy you can just use the fallowing command 
```
sudo apt-get install git-core
```

If you have any doubts about your distirbution and how to do it for yours you will find hundred of tutorials on the internet. You just need to install it no configuration is required

### Installing on Windows 
You will first need to download it from here :

Then you start installation. !! It is important to select use windows comand prompt. 
If you wish to use it for your own developpements as well then you should use default installation and change the paths in your windows settings to have git work on the commond prompt as well as with the git terminal. 

## Configure eXpansion for update
You will need to open the expansion settings window : 
**RightClick > Server Settings > Expansion Settings**

On first page you will check **use git update** 

And then enter a branch name. branch names are for different realeses, we have 3 at the moment 

* **master** Is the stable realese, it is tested and should work the best
* **nighty** Is slighly tested, it probably works well but can have strange bugs and behaviours
* **dev** Is what we have while coding, dev might not work at all sometimes and crash expansion. 

## Run Update
this is very simple you just use the command : 
```
/admin update
```

Then restart expansion 
```
/admin manialive restart
```

## How to solve your Problems

### eXpansion won't start after update
A few things could cause this one of them is a mistake we did, another is an update that didn't work. Before reporting the issue you should try the fallowing commands, it will help us to understand better where the problem is. 

You will need to run the commands in those 4 directories : 
* `libraries/ManiaLivePlugins/eXpansion`
* `vendor/maniaplanet/manialive-lib`
* `vendor/maniaplanet/manialib` 
* `vendor/maniaplanet/dedicated-server-api` 

* **Force another update :** 
```
git pull
```
Do this on all 4 direcotries please if there is any errors please report the errors with the result of the next command

And then try to start again. 

If the problem pesis

* **Check status :**
```
git stauts
```
Do this in 4 directories and report the results

We will fournish a script you can download and will be part to do this with and give some information so make it easier to debug this sort of problems :) 