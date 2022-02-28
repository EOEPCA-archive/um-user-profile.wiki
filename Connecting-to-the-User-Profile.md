* ⏬ [Getting Started](Home)
* ⏬ [Deploy and Configure the User Profile](Deploy-And-Configure-the-User-Profile)
* ⏬ [Chart Configuration](Chart-Configuration)
* ▶️ [Connecting to the User Profile (this page)](Connecting-to-the-User-Profile)
* ⏬ [Profile Edition and Removal](Profile-Edition-and-Removal)
* ⏬ [API Keys Management](API-Keys)
* ⏬ [License Management](License-Management)
* ⏬ [Terms and Conditions](Terms-and-conditions)
* ⏬ [Resource Control Monitoring](Resource-Control-Monitoring)

# First Steps

The User Profile service is exposed as a web interface through the endpoint '/web_ui'. The domain is hosted by the Login Service and it will ask for credentials in order to log into the service.

# Logging In

[[https://github.com/EOEPCA/um-user-profile/blob/develop/images/01-login.PNG]]

At this point, if you have signed into Gluu, the Single Sign On feature of the Login Service should automatically log in the user profile interface. In case the credentials had never been filled, locally you can use the administrator credentials defined in the configuration file of the repository.


> ⏭️ Next step: [Profile-Edition](Profile-Edition-and-removal)