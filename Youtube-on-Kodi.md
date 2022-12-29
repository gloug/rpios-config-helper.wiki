https://kodi.wiki/view/Add-on:YouTube

# Install Youtube add-on from Kodi repository

* install addon
* activate http remote control (Kodi-settings-service-control)

# Configure Personal API Keys

## sign-In on google developer page
https://github.com/anxdpanic/plugin.video.youtube/wiki/Personal-API-Keys

## get API key, Client ID, and Client secret
If you followed up the tutorial above to initialize your API keys on your developer account, they should be available here:
![](https://raw.githubusercontent.com/wiki/gloug/rpios-config-helper/images/google_api_keys.png)

fill up Youtube addon configuration:
```
Settings -> API -> Enable personal API keys = ENABLED
Settings -> API -> API Key = BLANK/EMPTY
Settings -> API -> API Id = BLANK/EMPTY
Settings -> API -> API Secret = BLANK/EMPTY
```
Shutdown Kodi

Manually edit **/home/pi/.kodi/userdata/addon_data/plugin.video.youtube/api_keys.json**

!!! warning "With this method you'll need to remove .apps.googleusercontent.com from your Client ID"

```
{
    "keys": {
        "developer": {}, 
        "personal": {
            "api_key": "API KEY HERE", 
            "client_id": "CLIENT ID HERE", 
            "client_secret": "CLIENT SECRET HERE"
        }
    }
}
```

