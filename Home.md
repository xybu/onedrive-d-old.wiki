Welcome to the onedrive-d wiki!
I want to add to the document how I made this into a systemd service.  I edited /etc/systemd/system and added a new file onedrive-d.service 
[Unit]
Description=Init task

[Service]
ExecStart=/usr/bin/system-d start

[Install]
WantedBy=multi-user.target
then I made it into a startup service through systemctl enable onedrive-d.service 
