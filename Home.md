Welcome to the ClickUp-Mail-Sync-Thunderbird-Addon wiki!

## ClickUp Mail Sync Thunderbird add-on

### What's in this repository 

The plugin Conscious ClickUp Thunderbird Mail Sync allows you to sync your Thunderbird emails with ClickUp.

The add-on will work with Thunderbird versions 128 and higher.

### Installing

Step 1 - Download the Add-on

```
Download the most recent version of the.XPI add-on from [release section](https://github.com/Ruvin/ClickUp-Mail-Sync-Thunderbird-Addon/releases). 
To manually install it, get into Thunderbird and select Tool > Add-ons > Extensions > Install Add-on from file.
```

Step 2 - Configure ClickUp

```
This plugin needed to be configured with Clickup 0Auth.

Create an OAuth app

[Note:] Only Workspace owners or admins can create OAuth apps.

    1. Log in to ClickUp.
    2. In the upper-right corner, click your avatar.
    3. Select Settings.
```



```  

    4. In the sidebar, click Apps. (Deeplink: https://app.clickup.com/settings/apps)
    5. Click Create new app. 
    6. Name the app and add a redirect URL.
    <img>

    7. You'll receive a client_id and secret.
    <img>


Later on, you can examine the app settings by going to Clickup API.
<img>


```

Step 3 - Configure the Add-on

```
 1. In your Thunderbird navigate
        Menu icon > Add-ons and Themes > Extensions > ClickUp Mail Sync > Options 
            OR 
        Tool > Add-ons and Themes > Extensions > ClickUp Mail Sync > Options
        <img> 

 2. Enter Client ID, Client Secret, Redirect URI
    [Note:] Redirect URI should be a proper URL starting from https://  
            Eg: https://app.clickup.com
            <img>

 3. First you have to click SAVE

 4. Next click 'Authenticate Clickup'. A popup will appear
    i) After choosing your workspace, click Next. Close the popup window manually if it hasn't already.
    <img>

 5. You will see your workspace name in the settings if the plugin has successfully authenticated

Congratulations! You have successfully set up the Clickup Mail Sync Thunderbird add-on.

```

Step 4

```
"ClickUp Mail Sync" icon will appear in the upper right corner of your Thunderbird. Additionally, the icon is visible in the message window as well.
```

## Authors

* **Ruvin Roshan - Conscious Solutions** - [Conscious Solutions](https://www.conscious.co.uk/)

### Support & Licensing 

This file is part of the Conscious Solutions ClickUp Mail Sync Thunderbird Plugin.

The Conscious Solutions ClickUp Mail Sync Thunderbird Plugin is Freeware:you can redistribute it and use for free.

The Conscious Solutions ClickUp  ClickUp Mail Sync Thunderbird Plugin is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.