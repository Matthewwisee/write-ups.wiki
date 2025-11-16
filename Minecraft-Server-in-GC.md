# 1. Install Java

Default install for ubuntu is 17 (using sudo apt install default-jdk), for this mc server installation, we need version 21:
```Bash
wget -O - https://packages.adoptium.net/artifactory/api/gpg/key/public | sudo tee /etc/apt/trusted.gpg.d/adoptium.asc
echo "deb https://packages.adoptium.net/artifactory/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/adoptium.list

sudo apt update
sudo apt install temurin-21-jdk
```

Verify version:
```Bash
java -version
```

# 2. Install minecraft server

Create directory for server
```Bash
mkdir ~/minecraft-server
cd ~/minecraft-server
```

install using curl
 - get the link from https://www.minecraft.net/en-us/download/server
```Bash
curl -o server.jar https://launcher.mojang.com/v1/objects/<hash>/server.jar
```

agree to terms
```Bash
sudo nano eula.txt
```
 - change value to true

run the server
```Bash
java -Xmx2G -Xms2G -jar server.jar nogui
```

# 3. Set up screen session on boot to run mc server

create a shell script
```Bash
sudo nano ~/minecraft-server/start.sh
```
insert the following:
```Bash
#!/bin/bash
cd /home/YOURUSERNAME/minecraft-server

if screen -list | grep -q "mcserver"; then
    exit 0
fi

exec screen -dmS mcserver java -Xmx2G -Xms2G -jar server.jar nogui
```
- change YOURUSERNAME
- screen -dmS mcserver

screen: starts a screen session

-d: starts the session detached (in the background)

-m: forces the creation of the session even if stdin is not a terminal

-S mcserver: names the screen session mcserver

---

change permission to make it executable
```Bash
chmod +x ~/minecraft-server/start.sh
```

# 4. Create systemd service

```Bash
sudo nano /etc/systemd/system/minecraft.service
```

insert 
```Bash
[Unit]
Description=Minecraft Server
After=network.target

[Service]
Type=forking
User=YOURUSERNAME
WorkingDirectory=/home/YOURUSERNAME/minecraft-server
ExecStart=/home/YOURUSERNAME/minecraft-server/start.sh
ExecStop=/usr/bin/screen -S mcserver -X stuff "stop$(printf \\r)"
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

# 5. Make it start on reboot

```Bash
sudo systemctl daemon-reload
sudo systemctl enable minecraft # creates symlink so it starts on reboot.
sudo systemctl start minecraft
```

# 6. Key file locations 
/home/YOURUSERNAME/minecraft-server/
 - minecraft server directory

/home/YOURUSERNAME/minecraft-server/start.sh
 - startup script (starts server inside screen session named mcserver)

/etc/systemd/system/minecraft.service
 - systemd service file
 - tells systemd how to start and stop process


