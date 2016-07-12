EMnify customers can exchange data traffic with their endpoints through an OpenVPN tunnel, enabling direct communication with the IPs of the mobile devices (no NAT applied). The tunnel is established between the EMnify Core Network and the customers VPN gateway or server.

Any traffic exchanged with the mobile devices is encrypted before transmitted over the public internet, therefore adding an additional layer of security and privacy. For that **no** VPN software needs to be installed on the device or any configuration changes to be done, the default EMnify APN does also support VPN flows.

## Setting Up OpenVPN Client on Linux/Ubuntu

### Install OpenVPN Software

Install openvpn package

        apt-get install openvpn

### Download and Install VPN Configuration File

Log in with your user account on the EMnify Portal and select the "Link" Icon on top/right. From there you can download a pre-configured configuration file, the filename is **client.conf**

Please store that file on your server in the folder /etc/openvpn.

### Create Credentials for Authentication

In the next steps you need to create a file called **credentials.txt** in the folder /etc/openvpn. You can choose to use your user credentials to authenticate or to use an application token (recommended) if you configure this on a dedicated server.

#### Authentication with User Credentials

The content of the credentials.txt must be just two lines, first line your username and second your password.

        username@domain.com
        YourPassword

If you do not want to store your credentials you can also choose to enter them each the VPN tunnel is established, if you prefer that option please comment out the line "auth-user-pass /etc/openvpn/credentials.txt" in the client.conf file.

#### Authentication with Application Token

When you run the OpenVPN client on a VPN gateway or application server it is recommended to use a dedicated application token. In this case the first line in the credentials.txt file needs to be filled with your EMnify organisation identifier and instead of the password you store the application token.

You can create application tokens when you log in to the EMnify Portal, select the "Link" Icon on top/right and then "Create New Application Token". Please Copy+Paste the token into the credentials file.

The content of the credentials file would then look like this

        orgId
        ApplicationToken

### Starting and Monitoring the OpenVPN connection

### Testing Successfull Data Connectivity

### Technical Details about IP Routing


