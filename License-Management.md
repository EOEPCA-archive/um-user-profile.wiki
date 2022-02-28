* ⏬ [Getting Started](Home)
* ⏬ [Deploy and Configure the User Profile](Deploy-And-Configure-the-User-Profile)
* ⏬ [Chart Configuration](Chart-Configuration)
* ⏬ [Connecting to the User Profile](Connecting-to-the-User-Profile)
* ⏬ [Profile Edition and Removal](Profile-Edition-and-Removal)
* ⏬ [API Keys Management](API-Keys)
* ▶️ [License Management (this page)](License-Management)
* ⏬ [Terms and Conditions](Terms-and-conditions)
* ⏬ [Resource Control Monitoring](Resource-Control-Monitoring)

# Getting Started

One of the attributes of the user is the Licenses which value is stored as a list of keys and values in JSON format.
This attribute can easily be modified with the interface located in the 'Licenses Management' tab on the navigation bar.

# Modifying Licenses

The page will show an empty list by default that can be incremented by filling the values on the input text.

[[https://github.com/EOEPCA/um-user-profile/blob/develop/images/05-License.PNG]]

The values on the left of the table represents the name of the License, while the values on the right are the License Key.
Once the changes are made the list will update when clicking the apply button.
The attribute will be stroed within the user data in the login service, this can be checked by logging in nto gluu and navigating to the user data. The values updated from the Licenses Management should be updated in Gluu's interface.

[[https://github.com/EOEPCA/um-user-profile/blob/develop/images/05-2Gluu.PNG]]

> ⏭️ Next step: [Terms and Conditions](Terms-and-conditions)