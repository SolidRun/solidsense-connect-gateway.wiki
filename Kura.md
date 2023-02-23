# Kura

- [Accessing Kura](#accessing-kura)
  - [Accessing the gateway Kura web interface](#accessing-the-gateway-kura-web-interface)
- [Execute commands on the gateway via Kura](#execute-commands-on-the-gateway-via-kura)

## Accessing Kura
### Accessing the gateway Kura web interface
After starting the gateway, you have to wait 4 min before being able to connect to Kura.  

**Default network configuration :**  
- Ethernet (eth0) => DHCP client. WAN interface  
- WiFi (wlan0) => Access point and DHCP server. LAN interface. IP 172.16.1.1  
- SSID = Gateway serial number  
- Password: "testKEYS"  
- To access Kura you need a computer that is on a network that can reach the gateway directly (no NAT) then type in your browser:  
- Kura4 (until Solidsense 1.1a): http://\<IP address or name>/kura  
- Kura5 (Solidsense 1.2 or higher): https://\<IP address or hostname>  
- Default credential to access Kura: admin/admin  

![kura-login](https://user-images.githubusercontent.com/103129261/214821485-d90bcf8d-3b0d-4b05-b5f9-08619317de39.png)

## Execute commands on the gateway via Kura  
Device / Command / Execute, no password needed  
![kura-execute-command](https://user-images.githubusercontent.com/103129261/214820594-048490e9-e0b0-4588-b9c4-a4d340be59dd.png)