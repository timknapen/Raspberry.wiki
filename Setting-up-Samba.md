#Setting up Samba for network access

First install samba

	sudo apt-get install samba samba-common-bin

Set the right settings for samba (but copy the settings file first

	sudo cp /etc/samba/smb.conf /etc/samba/smb-original.conf
	sudo nano /etc/samba/smb.conf

Check if your settings are OK

	testparm

Start that service

	sudo service samba restart
	
check permissions on the folders you want to share

	ls -l ./myFolder


