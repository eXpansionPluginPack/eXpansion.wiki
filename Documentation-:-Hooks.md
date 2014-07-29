# Hooks 

Once in a while we would like to change an existing behaviour or display of eXpansion, as lately our priority was for a stable program we have placed little hooks around. But we do plan to add hooks as we continue our developpement. 
So if you do need to change something and you can't find the hook in the documentation here you should contact us and if it is possible and logical we will place a hook to help you with your developpement. 
We must also consider that hooks will slow down the system so abusing them isn't a solution either. 

## What are hooks ?
If you have developped for drupla you have probably used hooks, we have based ourself on the same basic idea but the way we do it is different. 
First of all on our system to get a hook you will need to listen to an event, we will call it a hook event but in reality it is just as like other event in our system. You will find listeners interfaces to allow you to have auto completation during all the process. 
The hook event will pass to your listener function "the hook", an object that you may edit as you wish to change eXpansions default behaviour. 

### A Simple exemple
Sometime we do also use hooks on our own system, it is easier and cleaner then to use if/else to check if another plugin is loaded. A simple hook we have created is in the Map suggestion plugin, it changes the MX window in order to replace the queu the map button with a wish map button. And here is how it is done : 

* **First we need to implement the listener** So let our plugin implement.
```
ManiaLivePlugins\eXpansion\ManiaExchange\Hooks\ListButtons_Event
```

* **Now we need to listen for the hook** we may do this in the onReady method
```
ManiaLive\Event\Dispatcher::register(ManiaLivePlugins\eXpansion\ManiaExchange\Hooks\ListButtons::getClass(), $this);
```

* **And most importatly the listening function** If you use an IDE it should tell you about it and even create it for you. 
```
/**
 *
 * @param ManiaLivePlugins\eXpansion\ManiaExchange\Structures\HookData $buttons
 * @param $login
 *
 * @return mixed
 */
public function hook_ManiaExchangeListButtons($buttons, $login)
{
	//Removing queu button
	if (isset($buttons->data['queue'])) {
		unset($buttons->data['queue']);
	}

	//Adding wish button
	$button = new ButtonHook();
	$button->callback = array($this, 'addMapToWish');
	$button->label = 'Suggest';
	$buttons->data['suggest'] = $button;
}
```

* **Finally you need to remeber that your plugin might be unloaded** so in exp_onUnload you just need to unregister the hook, the event.
```
Dispatcher::remove(ListButtons::getClass(), $this);
```

## Why hooks ?
The main reason we have gone for a hook system instead of a system we you call to methods when your plugin starts and call other methods when your plugin dies is to keep things simple & also to allow plugin load/unload to be easy. 
We have such system for some of our plugins, for exemple the admin commands work that way but we see that it is complicated to later on remove a command from our data structure. The hook system has worse performances then then a particular system but it can be implemented quikly nearly anywhere in the code.
Of course like all solutions it has it's drawbacks and musn't be abused of. 

# Existing hooks : 

## Mania exchnage window : List of buttons
This hooks allows you to add/remove buttons from the maniaexchange search window.  
* **Hook Event : ** ManiaLivePlugins\eXpansion\ManiaExchange\Hooks\ListButtons
* **Hook Listener : ** ManiaLivePlugins\eXpansion\ManiaExchange\Hooks\ListButtons_Event

## More hooks to come 