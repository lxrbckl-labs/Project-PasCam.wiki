### `Installation`
```bash
#!/bin/bash


usb="/dev/sda1";
data=$PWD/data;
project="lxrbckl/project-pascam";

pDiscordToken="";


if [ ! -e $data ]; then

   sudo mkdir $data;
   sudo docker pull $project;

fi

sudo mount $usb $data;
sudo docker run -d --restart no -e discordToken=$pDiscordToken -v $data:/app/data $project;
```
*`Why this particular method is important; explain overriding default variables is available; if this is your first time using docker, then you may have to preface this by running the command docker login`*

---

### `Autosave System`
```bash
```bash
#!/bin/bash


data='data';
usb='/dev/sda1';

sudo umount $usb;
sleep 2
sudo mount $usb $data;
```
```
*`why this feature is important`*

---

### `Redundancy System`
```bash
#!/bin/bash


usb='/dev/sdb1';
datafile='data';
backupfile='backup';


if [ ! -e $filepath ]; then

  sudo mkdir $filepath;

fi

sudo mount $usb $backupfile;
sudo cp -r $datafile/* $backupfile;
```
*`Why this particular method is important; explain overriding default variables is available`*


### `Backup System`
```bash
#!/bin/bash


brokenfile='data';
workingfile='backup';


sudo rm -rf $brokenfile

sudo mkdir $brokenfile
sudo cp $workingfile/* $brokenfile;
```
*`Why this particular method is important; explain overriding default variables is available; replace directory names;`*

---

### `Resources`
> #### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-pascam/general)