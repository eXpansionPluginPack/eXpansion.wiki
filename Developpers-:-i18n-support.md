One of the best features of eXpansion is it's support multiple languages. When designed it was designed to be simple to use & fast.

# Creating A I18n plugin
First of all you need to define your language files in order to define the translations keys. I will remind ou here that eXpansion can only support languages that are supported by ManiaPlanet. 

## Creating the translations
You will place you translation files in the messages directory of your plugin. So for my test plugin this will be `libraries/ManiaLivePlugins/oliverde/test/messages`. In this folder you will need to create one txt file for each language. Let say we will do translations for french and english. So we create 2 files
```
en.txt
fr.txt
```

And now let say that our plugin sends a Hello World to the connecting players. We will put this content in the files
**en.txt**
```
Hello World
Hello World
```

**fr.txt**
```
Hello World
Bonjour le Monde
```

## Creating the plugin that will use them
In this part we will consider you have already read the tutorial about how to create plugins for eXpansion. If you didn't we suggest you should now. 
Create the MetaData & You plugin file. 

Now we will send a message to the player on player connect, so we will catch the onPlayerConnect($login) event . 
```
public function onPlayerConnect($login){
     $this->connection->chatSend(__('Hello World', $login), $login);
}
```
And you are right this is complicated, we are passing login as argument 2 times. Another problem of this is future use. You can't redirect chats that uses this system in order to show it in a nice window instead for exemple. So we will use what the BasicPlugin class of eXPansion offers us

```
public function onPlayerConnect($login){
     $this->exp_chatSendServerMessage('Hello World', $login);
}
```

## Variables in the text
Now that we have a plugin that will say Hello World to all connecting players we wish to change it so that it says Hello <nicknam> This is extremely easy. 

First of all let change the translation files : 
**en.txt**
```
Hello %s
Hello %s
```

**fr.txt**
```
Hello World
Bonjour %s
```

We will observe the use of %s that actually is used by the php [sprintf](http://www.php.net/manual/en/function.sprintf.php) function

We will also modify our code to look like the fallowing

```
public function onPlayerConnect($login){
     $this->exp_chatSendServerMessage('Hello World', $login, array($this->getPlayer($login)->nickName);
}
```

This way we define our variables, you may use %1, %2 when the order of the variables might change in different translations. 

# Optimizing the plugin 
