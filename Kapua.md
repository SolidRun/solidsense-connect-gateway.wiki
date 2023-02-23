Foreword
--------

Kapua is an Open Source cloud IoT platform managed by the Eclipse IoT group under the Eclipse foundation. It is made available to SolidSense users under the Eclipse license for test. The system can be used during Proof of Concept phase but is not intended to be used for production. There is no service warranty associated with the SolidSense Kapua instance.

Full Kapua documentation can be found on: [https://www.eclipse.org/kapua/documentation.php](https://www.eclipse.org/kapua/documentation.php "https://www.eclipse.org/kapua/documentation.php")

It is recommended for customer intending to use Kapua for their production environment to install their own instance in their production environment.

Connecting to Kapua
-------------------

The current URL to access the SolidSense Kapua is [https://kapua.solidsense.io](https://kapua.solidsense.io/ "https://kapua.solidsense.io/")

To connect to Kapua you need the username and password that have been assigned to you for your account by Solid-Run. This is allowing you to access Kapua a see all gateways assigned to your organization and only these ones.

This article is just a quick start guide for Kapua and does not by far describe all the available features.

<img src="https://user-images.githubusercontent.com/102627983/220947197-11d7fe6d-9643-45f9-ba92-66dd4ee8a018.png" width=75%>

Then select **Devices** on the left to see all the gateways of your account

Managing devices
----------------

<img src="https://user-images.githubusercontent.com/102627983/220950415-a8e67d59-4e88-48e4-97a0-81f1b01d0554.png" width=75%>

Devices with a green plug are connected while those with a yellow plug are not yet reachable and no action can be performed on these gateways. By clicking on 1 gateway connected there several information actions that can be done using the series of tabs below.

If a device that is expected to be seen is not appearing, this is most of the case a problem with the gateway MQTT credentials (account/username/password). Please re-check these parameters.

![Kapua-Devices-Actions](https://user-images.githubusercontent.com/102627983/220950967-a6b251a2-bcd0-47fc-be8c-ef8ebf320d57.png)

### Possible actions/information available

*   Description: access to the device/Kura main parameters
    
*   Tags => feature not described here
    
*   Events: list of all events related to the device. Allow to see when the device has been connected or disconnected. Events are available even if the device is not connected
    
*   Packages: list of optional packages (like the Wirepas configuration package) installed in Kura on the gateway. New package can also be added here.
    
*   Bundles: list of all software bundles (Java components) installed on the gateway. Linked to the OSGi framework.
    
*   Configuration: access to the configuration off all services running on the gateway and also to the configuration snapshots that can be downloaded for examination and uploaded to force a configuration change. Rollback to previous state can also be triggered here.
    
*   Commands: capability to send Linux command line commands to be executed on the gateway. The working directory in /tmp. Some files can be uploaded on the gateway (and will be stored in /tmp) in .zip format and will be unzipped automatically after download. Non zipped file will NOT be downloaded. This service (Command Service) needs to be enabled either on Kura or on Kapua before use.
    

![Kapua-Devices-Configuration](https://user-images.githubusercontent.com/102627983/220951229-33458d23-2588-40d1-be1c-4b7b99490ac9.png)

:warning: **Please note**

Changing the MQTT data transport parameters allow to re-parent a gateway to another account or another cloud, but if any parameter is wrong a direct connection to the gateway (via Kura web) will be needed to recover.

![Kapua-Devices-Commands](https://user-images.githubusercontent.com/102627983/220951336-34980fe7-63f7-4097-a402-12feb7de7243.png)

:warning: **Please note**

Commands are executed as root and there is no control nor security mechanism. So to use with great care to avoid to put the gateway in a non reachable state to will force a field operation to recover it.

Managing Kapua account
----------------------

### Adding user(s) to your account

It is always possible to add new users to your account using the Users screen

![Kapua-Users](https://user-images.githubusercontent.com/102627983/220952607-d4155fc6-f976-45a9-9e04-169ee8617122.png)

Click on the +add button and a pop-up window will open asking for the user name and password. Warning password rule is enforced and you need to follow the indications.

After the user as been created you need to assign to him a role and permissions otherwise it will not be able to perform any task. This is done using the bottom part of the screen with the Roles and Permissions tab.

### Adding Child Accounts

This is a powerful feature of Kapua. You can create a hierarchy of accounts to which user and gateways will be attached. Users belonging to an account at one particular level of the hierarchy will have access to all gateway that account and all child accounts. This is mainly used to create multi-tenant schemes where you can create child accounts per customer (or site or whatever) and then create accounts for gateways and users in that specific account.

![Kapua-Child-account](https://user-images.githubusercontent.com/102627983/220952668-c7a79424-1cb1-41b4-b142-3daaf6d11d2c.png)

After creating a child account you need to adjust the following settings:

*   Account service: to allow child accounts to be created from that account, so one more level in the herarchy
    
*   Device Registry service: to allow devices (gateways) to connect to this Kapua instance
    
*   User service: to allow creation of users associated with that account
    

Then we recommend to create 2 users associated with the new account:

*   One for the Kapua login with the admin role
    
*   One for the gateways with the thing role
