# Admin guide

Here is few chat commands you might find useful.

To restart or stop running eXpansion:
`/adm res exp`
`/adm stop exp`

to stop running dedicated & exp:
`/adm stop dedi`

fastly open config windows:

`/adm server` opens server management window
`/adm settings` opens eXpansion config settings 
`/adm plugins` opens plugin manager
`/adm groups` opens admin groups

## First steps after installation

A few useful tips to make server administration easier for you.

As currently there is no way to fetch infos on dedicated server files using dedicated API, the files needs to be configured manually in order to auto-save the changed values for next server restart.
`/adm settings` -->  click tab `Config files`

fill in your match settings file and dedicated_cfg.txt file and the server settings file.
the `Server setting`-files are very powerful, as all expansion settings are saved & loaded from them, this means also active plugins. There is already defined some for, like match or minimal configs for plugins.

## Enabling Dedimania
`/adm plugins` --> scroll down or search for dedimania, click the wrench icon next to the plugin and fill in your settings. After this enable the plugin, also remember to enable the dedimania widget, if you wish for graphical output of the records.


