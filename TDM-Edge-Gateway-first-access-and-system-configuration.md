
## FIRST ACCESS TO THE EDGE GATEWAY
At the first boot the Edge Gateway exposes an access point, with a own private WiFi network, useful for accessing the system. 

1. Insert the microSD card to the Raspberry Pi and connect to the 5V power supply;
2. Wait for the OS startup
3. From the networking interface of the PC look for a WiFi network with a name similar to ‘TDM_XXXXXXXX’, then connect using the password ‘***tdmedgegateway***’;

### **WARNING**: leaving the Edge Gateway Access Point enabled *when the WiFi client is configured* and the *passphrase has not been changed* and the *default one is in use*, can result in *unauthorized access to your network*. It is recommended to change the Edge Gateway AP WiFi passphrase at the first access or disable the AP-Feature of the Edge Gateway. More information about the Edge Gateway AP-Feature, can be found in the '***Change of the user password and WiFi passphrase***' section.
  
4. Connect to the Edge Gateway via SSH using the IP address ‘***192.168.2.1***’. 
  
  ```bash
ssh alarm@192.168.2.1  
  ```
  
  * At the login, use ‘*alarm*’ both for the username and the password.

  At this first login it is mandatory to change the access password:
  
  * type the current password ‘*alarm*’
  * type the new password (it should be composed of at least 8 characters)
  * re-type the new password to confirm it
  
  The SSH connection is terminated and it is possible to re-connect using the new password. 

## CONFIGURATION OF THE HOME WIFI NETWORK

**WARNING**: The ‘*root*’ user is disabled for security concerns. Administrative tasks are possible only by using the ‘***sudo***’ command.

5. Access to a privileged session typing the command:

  ```bash
sudo -s
  ```
  
  then insert the password.

6. Configure the Edge Gateway to connect to the local WiFi; *the command does not provide a prompt* but waits for input from the user:
  - replace ``<ESSID>`` with the SSID name of the home WiFi network
  - insert the password of the home WiFi network and press **ENTER**:

  ```bash
wpa_passphrase "<ESSID>" > /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
  ```

8. Restart the wireless interface to make changes effective:

  ```bash
  systemctl restart wpa_supplicant@wlan0
  ```
  
  The Edge console can be unresponsive for some seconds while trying to connect to the WiFi network.

9. If all the previous steps have been completed without errors, the IP address assigned from the local WiFi router can be retrieved by using the following command:

  ```bash
  ifconfig wlan0
  ```

  Note down the IP so that it can be used for later access and for configuring the monitoring stations.
  
10. If the previous commands were issued from a ‘***sudo***’ shell, exit by pressing **CTRL+D** or typing:

  ```bash
  exit
  ```


## PASSWORD CHANGE OF THE LOCAL USER

For later changes of the password of the ‘*alarm*’ user type:

  ```bash
passwd
  ```

then

  * type the current password ‘*alarm*’
  * type the new password (it should be composed of at least 8 characters)
  * re-type the new password to confirm it

## PASSPHRASE CHANGE OF THE EDGE AP WIRELESS LAN
To change the passphrase of the WiFi network activated by Edge Gateway, type:

  ```bash
sudo hostap_chpsk
  ```

then
  
  * type the new passphrase (it should be composed of at least 8 and max. 63 characters)
  * re-type the new passphrase to confirm it.

## ENABLE/DISABLE THE EDGE AP FUNCTIONALITY
Once configured to use the domestic WiFi, the Edge AP is disabled after the reboot.
It can be re-enabled editing the file '_**/etc/default/tdm-services**_' and setting the variable '_**ALWAYS_RUN_AP**_' to '_**1**_' (the default value is '_0_'):

  ```bash
ALWAYS_RUN_AP=1
  ```

In the same way, it can be disabled setting '_**ALWAYS_RUN_AP**_' to '_**0**_':

  ```bash
ALWAYS_RUN_AP=0
  ```

The settings will be effective after the reboot.
