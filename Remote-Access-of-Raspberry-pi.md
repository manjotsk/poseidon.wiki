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