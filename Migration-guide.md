# How to migrate xaseco2 database
## especially when you have no access to server commandline ?

By following this guide, you aknowledge you do this at your own sake and you, and you only take the resposibility.
If you fail or do mistake, and xaseco or expansion doesn't start anymore, or you mistakenly click something that may cause to wipe the database it's your problem. In that case consult your server administator to fix the issue.

OK, as you understand this, and if you are not familiar with server administrating, you might need to read some manuals, which is only good thing :)

# Procedure follows:
Since you have no access for command line, you have to import all data and then do migration at your own computer and then export data back. 

1. Install locally webserver
2. Run expansion once to generate the needed database structure.
3. Export both databases (xaseco and expansion) from your server
4. Start webserver and mysql
5. Connect to mysql admin panel and create 2 databases (xaseco and expansion)
6. Import datas back to databases
7. Run migration
8. Export database from localhost
9. Import to server

## 1. Install Local Webserver 
This example will use XAMPP as the server component for MySQL and PHP. You can also use WAMPP, Uniform-server or get the official service-packages for PHP and MySQL.

Installation package for XAMPP can be found at: http://www.apachefriends.org/en/xampp-windows.html

The recommended place to install XAMPP is at root of any hard drive, i.e. C:\xampp\, D:\xampp and so on. This installation guide will use C:\xampp for default location. 


## 2. Run expansion once 
yes, expansion must be started once to generate the right database structures.

## 3. Export both databases (xaseco and expansion) from your server

Login to your server controlpanel and locate database, hopefully you find phpmyadmin there sql adminpanel.
I'll use phpmyadmin as example, as it's most commonly used.

At left you see all your databases, find xaseco database and click it once

It opens tables display which starts something like this:


    [] maps	
    [] players
    [] players_extra


At top of page you should see panel like this:

`Structure     SQL    Search    Query    Export    Import   Operations    Privileges Routines   Event`

Select **export** and use quick export and format sql then just click **Go**  and save the file where you can find it.
Do exactly same for expansion databse.

##4. Start webserver and mysql
goto `c:\xampp\` and open **xampp-control.exe**, start both webserver and mysql.
If webserver doesn't start on windows 10, google on how to disable build-in webserver for windows 10 :)

5##. Connect to mysql admin panel and create 2 databases (xaseco and expansion)
after you've started the services, just click go to this address with your browser: http://127.0.0.1/phpmyadmin
It shouldn't ask for credentials, but if it requires login, see xampp documents for default password, you will need this later on.

click Databases at topbar, and use the inputbox to create **xaseco2** and **expansion** databases.

##6. Import datas back to databases

At left side you shuold see the new databases:
click database and use import from topbar to get the datas.

## 7. Run migration
download expansion from homepages http://ml-expansion.com and extract it somewhere.
There is folder called Tools\XasecoMigration

Fill in database infos and table names... you'll need xampp default mysql login infos for this:
it shuold be: root as user and an empty as password, if not, then consult xampp user manual.
then just run the migration.

## 8. Export database from localhost
use phpmyadmin to export the expansion database, this shuold be easy as you've done this now many times :)

## 9. Import to server
Import the database you just exported to your server. restart controller. done.
