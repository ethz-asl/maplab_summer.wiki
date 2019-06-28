# Access to the **mapbox**

## **mapbox** shares:

 * **mapbox-public:**
    * **Intended use:** Student project data and the maplab dataset bot
    * **Access:** ETHZ account and MAPBOX account

 * **mapbox-private:**
    * **Intended use:** Staff only. For research data that is shared between projects and teams, such as datasets and videos.
    * **Access:** MAPBOX account
 
 * **home:**
    * **Unique to each MAPBOX account**
    * **Intended use:** Your own research data.
    * **Access:** MAPBOX account

Contact Marius Fehr or Thomas Schneider to get a MAPBOX account (for staff only) or to enable your ETHZ login for mapbox-public (students).

**IMPORTANT:** The mapbox is only reachable from the ETH internal ethernet network, ETH WiFi networks will not work without VPN. Connect using [[ETH VPN] ](https://www1.ethz.ch/id/services/list/network/vpn/index_EN) if necessary. 

## Change your MAPBOX account password

 * Open the following address in your browser: `https://129.132.39.115/`
 * Click on your account in top right corner -> `Options` -> Tab `Change Password`

## Mount **mapbox** shares:

Install:
```
sudo apt-get install cifs-utils
```

Create the file ```/etc/samba/user_mapbox``` and add your NETHZ (students) / MAPBOX (staff) credentials:
```
username=<nethz_username> OR <mapbox_username>
password=<nethz_password> OR <mapbox_password>
```
**NOTE:** If your login with the MAPBOX account fails, try adding this line to the file:
```
domain=sambashare
```
Run:
```
sudo chmod 600 /etc/samba/user_mapbox
```

### For **students** or if you only need access to **mapbox_public**:

```
sudo mkdir /media/mapbox_public
```

Add the following to your /etc/fstab::
```
# MAPBOX
//129.132.39.115/mapbox-public /media/mapbox_public cifs dom=d,sec=ntlmssp,nounix,credentials=/etc/samba/user_mapbox,iocharset=utf8,gid=1000,uid=1000,file_mode=0777,dir_mode=0777 0 0
```

Now mount the drive:
```
sudo mount -a
```

### For **staff**:

```
sudo mkdir /media/mapbox_public
sudo mkdir /media/mapbox_private
sudo mkdir /media/mapbox_home
```

Add the following to your /etc/fstab:
```
# MAPBOX
//129.132.39.115/mapbox-public /media/mapbox_public cifs dom=WORKGROUP,sec=ntlmssp,nounix,credentials=/etc/samba/user_mapbox,iocharset=utf8,gid=1000,uid=1000,file_mode=0777,dir_mode=0777 0 0

# MAPBOX PRIVATE
//129.132.39.115/mapbox-private /media/mapbox_private cifs dom=WORKGROUP,sec=ntlmssp,nounix,credentials=/etc/samba/user_mapbox,iocharset=utf8,gid=1000,uid=1000,file_mode=0777,dir_mode=0777 0 0

# MAPBOX HOME
//129.132.39.115/home /media/mapbox_home cifs dom=WORKGROUP,sec=ntlmssp,nounix,credentials=/etc/samba/user_mapbox,iocharset=utf8,gid=1000,uid=1000,file_mode=0777,dir_mode=0777 0 0

```

Now mount the drive:
```
sudo mount -a
```