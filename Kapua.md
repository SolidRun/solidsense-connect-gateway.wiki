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

![](blob:https://solidrun.atlassian.net/29d3ed96-036a-49c4-bc26-e33855f9f830#media-blob-url=true&id=76c2b0c1-8c1e-4848-be3a-002c29ba972d&collection=contentId-264142858&contextId=264142858&mimeType=image%2Fpng&name=Kapua-Login.png&size=2093060&height=491&width=982&alt=)

Then select **Devices** on the left to see all the gateways of your account

Managing devices
----------------

![](blob:https://solidrun.atlassian.net/638efd5a-0dab-48dc-8bb8-2e4efa784138#media-blob-url=true&id=30f31fd7-acbb-464c-a2e7-37703a5c4f35&collection=contentId-264142858&contextId=264142858&mimeType=image%2Fpng&name=Kapua-Devices.png&size=98088&height=525&width=987&alt=)

Devices with a green plug are connected while those with a yellow plug are not yet reachable and no action can be performed on these gateways. By clicking on 1 gateway connected there several information actions that can be done using the series of tabs below.

If a device that is expected to be seen is not appearing, this is most of the case a problem with the gateway MQTT credentials (account/username/password). Please re-check these parameters.

![](blob:https://solidrun.atlassian.net/78bfb562-390a-44c5-ae62-9377f0592ac0#media-blob-url=true&id=d2e0a06e-2f2d-46e5-932b-fa6012457163&collection=contentId-264142858&contextId=264142858&mimeType=image%2Fpng&name=Kapua-Devices-Actions.png&size=110915&height=536&width=987&alt=)

### Possible actions/information available

*   Description: access to the device/Kura main parameters
    
*   Tags => feature not described here
    
*   Events: list of all events related to the device. Allow to see when the device has been connected or disconnected. Events are available even if the device is not connected
    
*   Packages: list of optional packages (like the Wirepas configuration package) installed in Kura on the gateway. New package can also be added here.
    
*   Bundles: list of all software bundles (Java components) installed on the gateway. Linked to the OSGi framework.
    
*   Configuration: access to the configuration off all services running on the gateway and also to the configuration snapshots that can be downloaded for examination and uploaded to force a configuration change. Rollback to previous state can also be triggered here.
    
*   Commands: capability to send Linux command line commands to be executed on the gateway. The working directory in /tmp. Some files can be uploaded on the gateway (and will be stored in /tmp) in .zip format and will be unzipped automatically after download. Non zipped file will NOT be downloaded. This service (Command Service) needs to be enabled either on Kura or on Kapua before use.
    

![](blob:https://solidrun.atlassian.net/6faa7e52-a84a-4545-a888-13e4cf3e21e6#media-blob-url=true&id=c5b5211c-c85b-46f2-a95c-716efa54108a&collection=contentId-264142858&contextId=264142858&mimeType=image%2Fpng&name=Kapua-Devices-Configuration.png&size=97780&height=493&width=808&alt=)

**Please note**

Changing the MQTT data transport parameters allow to re-parent a gateway to another account or another cloud, but if any parameter is wrong a direct connection to the gateway (via Kura web) will be needed to recover.

  
  

![](blob:https://solidrun.atlassian.net/7d8c7580-94b3-4a40-9aff-64d4fa751b1d#media-blob-url=true&id=9d4943f2-d052-4249-9805-09588aa090bd&collection=contentId-264142858&contextId=264142858&mimeType=image%2Fpng&name=Kapua-Devices-Commands.png&size=90858&height=525&width=809&alt=)

**Please note**

Commands are executed as root and there is no control nor security mechanism. So to use with great care to avoid to put the gateway in a non reachable state to will force a field operation to recover it.

Managing Kapua account
----------------------

### Adding user(s) to your account

It is always possible to add new users to your account using the Users screen

![](blob:https://solidrun.atlassian.net/3c98bcb2-8646-4931-9b07-a5b1827b73ba#media-blob-url=true&id=9d488e98-6a11-44d8-93c3-0c696204bb7c&collection=contentId-264142858&contextId=264142858&mimeType=image%2Fpng&name=Kapua-Users.png&size=64557&height=505&width=984&alt=)

Click on the +add button and a pop-up window will open asking for the user name and password. Warning password rule is enforced and you need to follow the indications.

After the user as been created you need to assign to him a role and permissions otherwise it will not be able to perform any task. This is done using the bottom part of the screen with the Roles and Permissions tab.

### Adding Child Accounts

This is a powerful feature of Kapua. You can create a hierarchy of accounts to which user and gateways will be attached. Users belonging to an account at one particular level of the hierarchy will have access to all gateway that account and all child accounts. This is mainly used to create multi-tenant schemes where you can create child accounts per customer (or site or whatever) and then create accounts for gateways and users in that specific account.

![](blob:https://solidrun.atlassian.net/6bf2a46f-3360-4d99-a723-4ae61be7c28c#media-blob-url=true&id=f0c848eb-dbee-41bc-a411-358444cbf496&collection=contentId-264142858&contextId=264142858&mimeType=image%2Fpng&name=Kapua-Child-account.png&size=82050&height=507&width=983&alt=)

After creating a child account you need to adjust the following settings:

*   Account service: to allow child accounts to be created from that account, so one more level in the herarchy
    
*   Device Registry service: to allow devices (gateways) to connect to this Kapua instance
    
*   User service: to allow creation of users associated with that account
    

Then we recommend to create 2 users associated with the new account:

*   One for the Kapua login with the admin role
    
*   One for the gateways with the thing role
