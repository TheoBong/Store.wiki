# **Limitations**
Although the only officially supported spigot version is 1.8, other spigot versions may work.
The plugin was tested on a 1.8 server using viaversion and viarewind.

# **Permission Nodes**
/lookup: store.admin
/store reload: store.admin

# **Before reporting an issue**
If the configuration is invalid, certain features will simply just not work. Make sure all configuration values are valid before reporting a bug.
We do not officially support any other server versions than 1.8, however, you can still report issues on unsupported versions and we'll try our best to fix them.

# **General Information**
JSON files save everytime there it is modified as well as when the plugin disables. 
config.yml file loads everytime the server starts, if you make config changes, you must restart the server.

The plugin uses 1.8 spigot-api (No NMS code) so it should have good server jar support.
The plugin uses PayPal's Java API to connect with PayPal's REST API.

# **Setup Process**
1. Register a PayPal business account at https://www.paypal.com/us/business/
2. Go to https://developer.paypal.com/developer/applications
3. Create an APP (name it whatever you want)
4. The only permission this plugin needs is "Accept Payments" - you should unselect all other permissions for security reasons
5. Copy the client-id and secret into the config.yml of the plugin.
6. Configure the plugin to your liking and enjoy!