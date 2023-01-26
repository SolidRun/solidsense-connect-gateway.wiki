# Kura
## Accessing Kura
After starting the gateway, you have to wait 4 min before being able to connect to Kura.  
For Solidsense 2.0 or higher version, Kura 5.x is installed, the link to access it is: https://\<IP address or hostname>  
Default credential to access Kura: admin/admin  
![kura-login](https://user-images.githubusercontent.com/103129261/214821485-d90bcf8d-3b0d-4b05-b5f9-08619317de39.png)

### Accessing the gateway Kura web interface
**Default network configuration**  
Ethernet (eth0) => DHCP client. WAN interface  
WiFi (wlan0) => Access point and DHCP server. LAN interface. IP 172.16.1.1  
SSID = Gateway serial number  
Password: "testKEYS"  
To access Kura you need a computer that is on a network that can reach the gateway directly (no NAT) then type in your browser:  
Kura4 (until Solidsense 1.1a): http://<IP address or name>/kura  
Kura5 (Solidsense 1.2 or higher): https://<IP address or hostname>  
Default credential to access Kura: admin/admin  

## Execute commands on the gateway via Kura  
Device / Command / Execute, no password needed  
![kura-execute-command](https://user-images.githubusercontent.com/103129261/214820594-048490e9-e0b0-4588-b9c4-a4d340be59dd.png)


# Custom configuration file
[List of existing configuration files](https://images.solidsense.io/SolidSense/custom_yml/index.html)  
Place the file in /data/solidsense/config/SolidSense-conf-custom.yml  
Example :
`wget https://images.solidsense.io/SolidSense/custom_yml/SolidSense-conf-custom-wirepas-for-N6.yml -O /data/solidsense/config/SolidSense-conf-custom.yml`


# Configure Wirepas
Put SolidSense-conf-custom-wirepas-for-Nx.yml configuration file according to your board (N6 or N8)  
[List of existing configuration files](https://images.solidsense.io/SolidSense/custom_yml/index.html)  

You can configure Wirepas by editing your configuration file or in Kura.  

In the menu on the left appear 3 options to configure the wirepas sinks, broker, …  
![kura-wirepas-menu](https://user-images.githubusercontent.com/103129261/214822900-0802bfd3-bd83-40b1-a57e-8906d7d18ef2.png)
