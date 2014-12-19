# Install Tutorial
## Environment for Debian-based Linux 

Installing a server environment to Debian-based Linux, like Ubuntu is quite easy. You can do it via terminal or using synaptic package manager with graphical interface. This instructions will use terminal commands to guide you though the installation process..

You will need following packages, please use your package manager to install them:
```
apache2 
mysql-server
mysql-client
php5
php5-cli
php5-mysql
php5-curl
php5-sqlite
phpmyadmin
libapache2-mod-php5
```

If you know you can use apt-get to install, here is the commands for you:
<pre>
sudo apt-get update
sudo apt-get install apache2 mysql-server mysql-client php5 php5-cli php5-mysql php5-curl php5-sqlite phpmyadmin libapache2-mod-php5
</pre>

Enter your password and it installs all the needed applications for you.

## MySQL 

To set up MySQL databases, please launch your web-browser and type-in following address: [http://127.0.0.1/phpmyadmin](http://127.0.0.1/phpmyadmin)

Once logged in:
Click <code>privileges</code>
Click <code>add a new User</code>

If you are setting up multiple servers, a good naming idea might be:
exp_server1, exp_server2 or if you have already chosen the login names of the servers then use those to make individual databases.

Below is example of the view you should have

<pre>
User name: exp_server1
Host: localhost 
Password: ********
Re-type: ********
Database for user: 
{ } none 
{x} create database with same name and grant all privileges. 
{ } Grant all privileges on wildcard name (username\%) 
</pre>

Click the little <code>Go</code> button at bottom right and we now are set up for MySql part.

## eXpansion

Extract the newly downloaded archive on your server. 

Once inside the newly created directory run the fallowing command to allow linux to start eXpansion : 
`chmod +x run`

## Configuration

Configuring eXpansion is extremely simple. It should not take you longer than 10 minutes to get this running at this point.

Open the `config.ini` file that is in the config directory. If in doesn't exist: 
copy the `exemple-config.ini` and rename it as `config.ini`. We are going to edit only 7 lines. 

You will configure your dedicated settings in the part of the file that looks like this
```
;------------------\
; Dedicated Server
;------------------
server.host = '127.0.0.1'
server.port = 5001
server.user = 'SuperAdmin'
server.password = 'SuperAdmin'
```
in 90% of the situations you need only to configure you port number. All the values here excpept the host can be found in the dedicated configuration file you used to start your dedicated server. 

Now we need to configure the database. 
```
; Connection configuration
database.host = '127.0.0.1'
database.port = 3306
database.username = 'exp_server1'
database.password = '123456'         ;bad exemple
database.database = 'exp_server1'
```
Here you will only need to change `username`, `password`, and `database name`. If you have being fallowing this tutorial from the beginning your username and database name should be `exp_server1`.

Finally you need to add 1 master admin to your configuration. You will be able to add more admins in game. The admin added here is the special 'Super Master Admin' he can't be removed ingame. 
```
manialive.admins[] = 'yourloginhere'
```
just replace the `yourloginhere `by your login and you are done with the configuration. 

You might be wondering, but I haven't set up any plugins or anything? well don't worry, eXpansion will load plugins compatible with your gamemode and title. Some plugins needs to be activated separately but we are working in an ingame tool to do this and meanwhile we will write a simple tutorial as well. 

## Run 

Now you may run the following command to start the server : 
`./run --start`

You may stop eXpansion in game with the fallowing command
`/admin stop exp`

or by using the following command in the terminal
`./run --stop`