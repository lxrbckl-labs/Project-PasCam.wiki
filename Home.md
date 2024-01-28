### `Installation`
```bash
#!/bin/bash


usb="/dev/sda1";
datafile=$PWD/data;
project="lxrbckl/project-pascam";

pDiscordToken="";


if [ ! -e $datafile ]; then

   sudo mkdir $datafile;
   sudo docker pull $project

fi


sudo mount $usb $datafile
sudo docker run -e discordToken=$pDiscordToken -v $datafile:$datafile $project
```
*`Why this particular method is important; explain overriding default variables is available; if this is your first time using docker, then you may have to preface this by running the command docker login`*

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


run=1;
datafile='data';
backupfile='backup';


if [ $run -eq 1 ]; then

  sudo rm -r $datafile/*;
  sudo cp $backupfile/* $datafile;

  echo 'Backup was successful.';

fi
```
*`Why this particular method is important; explain overriding default variables is available`*

---

### `Resources`
> #### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-pascam/general)