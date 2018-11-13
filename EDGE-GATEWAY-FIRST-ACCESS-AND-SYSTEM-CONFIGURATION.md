### 2.2 FIRST ACCESS TO THE EDGE GATEWAY AND WIFI CONFIGURATION
At the first boot the Edge Gateway exposes an access point, with a own private WiFi network, useful for accessing the system. 

1. Insert the microSD card to the Raspberry Pi and connect to the 5V power supply;
2. Wait for the OS startup
3. From the networking interface of the PC look for a WiFi network with a name similar to ‘TDM_XXXXXXXX’, then connect using the password ‘***tdmedgegateway***’;

  ### **WARNING**: leaving the local WiFi of the Edge active **without changing the default password is a risk because expose the system to unauthorized accesses**. It is recommended to change the password at the first access or turn off the local WiFi of the Edge by using the commands specified in the '***Change of the user password and WiFi passphrase***' section.
  
4. Connect to the Edge via SSH using the IP address ‘***192.168.2.1***’. 
  
  ```bash
ssh alarm@192.168.2.1  
  ```
  
  * At the login, use ‘*alarm*’ both for the username and the password.

  At this first login it is mandatory to change the access password with the following procedure:
  
  * type the current password ‘*alarm*’
  * type the new password (it should be composed of at least 8 characters)
  * re-type the new password to confirm it
  
  At this point the SSH connection is terminated and it is possible to re-connect using the new password.
  

#### Configuration of the local WiFi on the Edge Gateway

**WARNING**: The ‘*root*’ user is disabled for security concerns. Administrative tasks are possible only by using the ‘***sudo***’ command.

5. Access to a privileged session typing the command:

  ```bash
sudo -s
  ```
  
  then insert the password.

6. Configure the Edge Gateway to enable the connection to the local WiFi; replace <ESSID> with the SSID name of the local WiFi in the following command:

  ```bash
wpa_passphrase "<ESSID>" > /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
  ```
  
7. The previous command does not provide an output but waits for an input from the user; insert the password of the local WiFi and press **ENTER**;

8. Restart the wireless interface to make changes effective:

  ```bash
  systemctl restart wpa_supplicant@wlan0
  ```

9. If all the previous steps have been completed without errors, the IP address assigned from the local WiFi router can be retrieved by using the following command:

  ```bash
  ifconfig wlan0
  ```
  Note down the IP so that it can be used for later access and for configuring the monitoring stations.
  
10. If the previous commands were issued from a ‘***sudo***’ shell, exit by pressing **CTRL+D** or typing:

  ```bash
  exit
  ```


#### Change of the user password and Wifi passphrase

For later changes of the password of the ‘*alarm*’ user type:

  ```bash
passwd
  ```

then

  * type the current password ‘*alarm*’
  * type the new password (it should be composed of at least 8 characters)
  * re-type the new password to confirm it
  
To change the passphrase of the WiFi network activated by Edge Gateway, type:

  ```bash
sudo hostap_chpsk
  ```

then
  
  * type the new passphrase (it should be composed of at least 8 and max. 63 characters)
  * re-type the new passphrase to confirm it.

It is possible to disable the WiFi network activated by Edge Gateway if not needed by using the following commands:

  ```bash
sudo systemctl disable start_ap
sudo systemctl stop start_ap
  ```

### 2.3 INSTALLATION OF THE TDM SOFTWARE
To execute the operation described in the next sections, access via SSH to the Edge Gateway by using the previously annotated IP address and the ‘*alarm*’ user. Then, access to a privileged session typing:

  ```bash
sudo -s
  ```

and insert the password.

#### 2.3.1 Development version 

  ```bash
cd /opt
git clone https://github.com/tdm-project/tdm-edge.git
cd tdm-edge
git checkout develop
  ```