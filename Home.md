### `Installation`
```
usb="sda1";
datafile="data";
project="project-pascam";

pDiscordToken="";


if [ ! -e $datafile ]; then

   sudo mkdir $datafile;
   sudo docker pull lxrbckl/$project

fi


sudo mount "/dev/"$usb $datafile
sudo docker run -e discordToken=$pDiscordToken -v $datafile:$datafile $project
```
*`Why this particular method is important; explain overriding default variables is available`*

---

### `Redundancy System`
```
#!/bin/bash


datafile='data';
backupfile='backup';


if [ ! -e $filepath ]; then

  sudo mkdir $filepath;

fi


cp -r $datafile/* $backupfile;
```
*`Why this particular method is important; explain overriding default variables is available`*
