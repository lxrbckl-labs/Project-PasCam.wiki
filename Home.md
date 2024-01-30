### `Boot Script`
```bash
#!/bin/bash


user='';
usb="/dev/sda1";
data=/home/$user/data;
project="lxrbckl/project-pascam";

pDiscordToken="";


if [ ! -e $data ]; then

   sudo mkdir $data;
   sudo docker pull $project;

fi

sudo mount $usb $data;
sudo docker run -d --restart no -e discordToken=$pDiscordToken -v $data:/app/data $project;
```
*`Why this particular method is important; explain overriding default variables is available; if this is your first time using docker, then you may have to preface this by running the command docker login; be sure to make all of these files executable`*

---

### `Autosave System`
```bash
#!/bin/bash


user='';
usb1='/dev/sda1';
usb2='/dev/sdb1';
data=/home/$user/data;
backup=/home/$user/backup;


sudo umount $usb1;
sudo umount $usb2
sleep 2;
sudo mount $usb1 $data;
sudo mount $usb2 $backup;
```
*`why this feature is important`*

---

### `Redundancy System`
```bash
#!/bin/bash


user='';
usb='/dev/sdb1';
data=/home/$user/data;
backup=/home/$user/backup;


if [ ! -e $backup ]; then

  sudo mkdir $backup;

fi

sudo mount $usb $backup;
sudo cp -r $data/* $backup;
```
*`Why this particular method is important; explain overriding default variables is available`*


### `Backup System`
```bash
#!/bin/bash


user='';
data=/home/$user/data;
backup=/home/$user/backup;


sudo rm -rf $data

sudo mkdir $data
sudo cp -r $backup/* $data;
```
*`Why this particular method is important; explain overriding default variables is available; replace directory names;`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-pascam/general)