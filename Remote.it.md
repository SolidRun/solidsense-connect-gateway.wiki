# Using Remote.it to access SolidSense gateway

When a gateway is in operation, it is seldom directly accessible because it own IP address is local to the sub-network it is hooked on and behind NAT routers and firewalls. A gateway can access a remote application crossing the routers (if the port is open), but the reverse is not true.

Using Kapua, it is possible to launch some commands on the gateway using the command service, but this is limited and can be tedious for complex operations and debugging.

One solution is to setup a VPN, but although this is bring some benefits by improving security and allowing 2 way communications on the VPN address space, it is also complex to setup and manage.

There is a solution on the market that has been developed to allow remote access to devices in a lightweight manner: [Remote.it](https://remote.it/)

That service is very simple to setup and use:

1. Create an account on the service, there is a free plan to test then you can upgrade to commercial plans.
2. Install the client on the gateway (see additional information below)
3. Configure the client (see below)
4. From the web page of the service, you can then open a Kura web interface or get a proxy url to open an SSH session.

## Installing the [Remote.it](http://remote.it/) client on the gateway
First, depending on your gateway, execute the one of the following commands to install the binary on the gateway. It will install the binary in the folder `/usr/bin/` and rename it "remoteit" :  
N6 gateway: `wget https://downloads.remote.it/cli/v3.0.38/remoteit.arm-v7-linux -O /usr/bin/remoteit`  
N8 gateway: `wget https://downloads.remote.it/cli/v3.0.38/remoteit.aarch64-linux -O /usr/bin/remoteit`  
(You can check the latest version [here](https://www.remote.it/download-list?platform-list=linux-debian&products=cli#Download-Results))

Then execute installation:
```
chmod +x /usr/bin/remoteit
sudo remoteit agent install
```
The remote.it is now installed, you can execute for example `remoteit help` to see the list of commands.  

Then you need to signin to your remoteit account, email and password:  
```
sudo remoteit signin
```
Or also `sudo remoteit signin --user <email> --pass <password>`  

Finally, register the gateway in remote.it accound. We recommend to use the serial number as device name:  
```
sudo remoteit register --name `hostname`
```
You should see the gateway in your remote.it account 😊

<img src="https://user-images.githubusercontent.com/103129261/227221868-fbeed45b-712a-4147-a272-67444fbd4874.png" width=70%>

## Configuring the services between remote.it and the gateway

To access the gateway the recommendation is to create 2 local services, for Kura and ssh:
- Kura (https on port 443)
- ssh (on port 22 by default)

#### Via command line:  
```
remoteit add --name ssh --type SSH --port 22
remoteit add --name Kura --type HTTPS --port 443
```
If you just type `sudo remoteit add`, it will ask you to enter the name, service type, ...

#### Or Directly on remote.it application website:  
<img src="https://user-images.githubusercontent.com/103129261/227227172-5d7009a7-ee74-4ace-840f-f55218eb4600.png" width=80%>

## Link to documentation from remote.it website :  
[Remoteit cli binaries](https://www.remote.it/download-list?platform-list=linux-debian&products=cli#Download-Results), N6: [Linux arm-v7](https://downloads.remote.it/cli/v3.0.38/remoteit.arm-v7-linux) | N8: [Linux aarch64](https://downloads.remote.it/cli/v3.0.38/remoteit.aarch64-linux)  
[Installation remote.it cli](https://docs.remote.it/software/cli/overview)  
[CLI usage](https://docs.remote.it/developer-tools/cli-usage)  