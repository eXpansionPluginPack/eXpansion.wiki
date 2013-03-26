# Install Tutorial

To install eXpansion, you first need a working ManiaLive installation which needs a working ManiaPlanet Dedicated server.
 
You can follow the installation guide there, but in Windows make the default install to a hard drive root i.e. <code>C:\tm_dedicated\server1</code> or <code>D:\tm_dedicated\server1</code> on Linux you can choose your home directory, or use the
<code>/opt/tm_dedicated/server1</code> remember to assign proper user and user group with needed rights to the folder.

## Environment for Windows 
 
This example will use XAMPP as the server component for MySQL and PHP. You can also use WAMPP, Uniform-server or get the official service-packages for PHP and MySQL.
 
Installation package for XAMPP can be found at:
[http://www.apachefriends.org/en/xampp-windows.html](http://www.apachefriends.org/en/xampp-windows.html)

The recommended place to install XAMPP is at root of any hard drive, i.e. <code>C:\xampp</code>,
D:\xampp and so on. This installation guide will use <code>C:\xampp</code> for default location.
After installing and doing the basic security settings open the following directory:
<code>c:\xampp\php</code>

Find file named <code>php.ini</code> and use Notepad++ to edit the file contents.
 
  - Search for <code>php_curl</code> it should be somewhere near line 950. 
  - Remove semicolon from the start of the line, the text-color changes from green to black this means the option is enabled.
  - Search for php_sqlite and remove the semicolon if any, do same for php_sqlite3
  - Write following additional line at the end of the extensions: 
     - <code>extension=php_openssl.dll</code>
  - Save and close the editor for now.

## Environment for Debian-based Linux 

Installing a server environment to Debian-based Linux, like Ubuntu is quite easy. You can do it via terminal or using synaptic package manager with graphical interface. This instructions will use terminal commands to guide you though the installation process. If you prefer to use graphical environment, just search for the packages and install them with synaptic or other application installer.

To install the needed software, type the following lines at terminal:
<pre>
sudo apt-get update
sudo apt-get install apache2 mysql-server mysql-client php5 php5-cli php5-mysql php5-curl php5-sqlite phpmyadmin 
</pre>

Enter your password and it installs all the needed applications for you.

## MySQL 

To set up MySQL databases, please launch your web-browser and type-in following address: [http://127.0.0.1/phpmyadmin](http://127.0.0.1/phpmyadmin)

Once logged in:
Click <code>privileges</code>
Click <code>add a new User</code>

If you are setting up multiple servers, a good naming idea might be:
manialive_server1, manialive_server2 or if you have already chosen the login names of the servers then use those to make individual databases.

Below is example of the view you should have

<pre>
User name: manialive_server1
Host: localhost 
Password: ********
Re-type: ********
Database for user: 
{ } none 
{x} create database with same name and grant all privileges. 
{ } Grant all privileges on wildcard name (username\%) 
</pre>

Click the little <code>Go</code> button at bottom right and we now are set up for MySql part.

## Manialive 
To obtain the latest packages for ManiaLive use following links:
[http://code.google.com/p/manialive/downloads/list ](http://code.google.com/p/manialive/downloads/list )

Download latest ManiaLive up to date and the standard plug-ins. You should have dedicated server installed already, you can use that directory or do separate directory for server controller. Let’s assume you did the directories like suggested earlier in this document. So head to <code>C:\tm_dedicated\</code>

Unzip the ManiaLive zip package there. It should create a folder named <code>manialive_2.7</code>
Now rename that to something useful like <code>manialive_server1</code>

Go to the newly made folder and extract the zip containing latest eXpansion to the directory.
	
### Windows

edit <code>c:\tm_servers\manialive\run.ini<code>
<pre>
;do not edit this line
phpPath=C:\xampp\php\php.exe 
</pre>

Save and quit.

### Linux 
type: 
<pre>
which php
</pre>
it should say it’s <code>/usr/bin/php</code>, if not then use the one it gives.

edit <code>/opt/tm_servers/manialive_server1/run.ini</code>
and point the full path to php:

<pre>
;do not edit this line
phpPath=/usr/bin/php
</pre>
Save and quit.

