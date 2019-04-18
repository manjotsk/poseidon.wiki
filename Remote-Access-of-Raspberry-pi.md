Access the test raspberry pi using the following public key.
To access the pi, Ask the admin for the keyphrase, or ask the admin to generate new key.

SHA256:7EgVdCTZ1m9jXXm8dtk7YvrAYPqwbWeL9nE6AFnUpDU msingh1_bemba16@thapar.edu
ssh-rsa AAAAB3NzaC1yc2EAAAADAQAB

Steps to share folders for Raspberry pi over network
1. sudo apt update
2. sudo apt-get install samba
3. sudo nano /etc/samba/smb.conf
4. Enable your Raspberry Pi as a WINS server by changing the entry wins support to yes and Replace MYWORKGROUP with the name of your workgroup. Save and exit the file. <br/>
`workgroup = MYWORKGROUP <br/>
wins support = yes` <br/>
5. Make new directory that we'll want to share, and hence change it's permissions. <br/> a. `sudo mkdir /home/pi/share`  <br/>b. `chmod 777 /home/pi/share`
6. Again edit the config file of samba <br/>
[pishare] <br/>
  	comment = Pi Shared Folder <br/>
 	path = /home/pi/shared <br/>
	browsable = yes <br/>
	guest ok = yes <br/>
 	writable = yes <br/>
7. restart samba <br/> `pi@raspberrypi:~ $ sudo /etc/init.d/samba restart`
NOTE: If Errors occures, Simple replact the config by following.
	[global] <br/>
	workgroup = POSEIDON <br/>
	netbios name = Raspi3 <br/>
	server string = RasPi-Fileserver <br/>
	dns proxy = no <br/>
	log file = /var/log/samba.log.%m <br/>
	max log size = 1000 <br/>
	syslog = 0 <br/>
	panic action = /usr/share/samba/panic-action %d <br/>
	security = user <br/>
	encrypt passwords = true <br/>
	passdb backend = smbpasswd <br/>
	smb passwd file = /etc/samba/passwd.smb <br/>
	map to guest = Bad User <br/>
	guest account = nobody <br/>
	
	[project] <br/>
	path = /home/pi/share <br/>
	comment = HardDisk 500GB <br/>
	browseable = yes <br/>
	force create mode = 666 <br/>
	force directory mode = 777 <br/>
	read only = no <br/>
	guest ok = yes <br/>
8. curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
sudo apt-get install -y nodejs