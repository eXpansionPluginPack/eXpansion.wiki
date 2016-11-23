# Installing on modern linux with php7.0

Install all required support packages:

```
sudo apt-get install php mysql-server-5.7 php7.0-curl php7.0-gd php7.0-json php7.0-mysql php7.0-mbstring php7.0-xml php7.0-xmlrpc
```

Extract newest eXpansion from the .zip
run ```php setup.php```

.. and you have it running :)

notice: due php-readline restriction, the password fields will be visible (not sure if there is a way keep it hidden)