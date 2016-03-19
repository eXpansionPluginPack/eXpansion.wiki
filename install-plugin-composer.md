# Install a new Plugin using Composer
The best way to install a new plugin to eXpansion is by using composer. This means the plugin will be updated automatically the same way eXpansion is. 

> Check [How to use AutoUpdate feature of eXpansion](https://github.com/eXpansionPluginPack/eXpansion/wiki/Admin---Using-&-Debug-AutoUpdate)

Plugins that are compatible with composer will give you a composer line requirements. The requirement should look like this : 
```"ml-expansion/plugin-esl-yolo" : "dev-master"```

Open the composer.json file with notepad++ or any other file edition tool. 

Find the line with 
```"require": {```

Just after this line add the new requirement and a comma, the requirment should look like this : 
```
    "require": {
        "ml-expansion/plugin-esl-yolo" : "dev-master",
	"ml-expansion/expansion": "dev-dev"
    },
```

Then run the update procedure. 