### `Installation`
```bash
#!/bin/bash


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
*`Why this particular method is important; explain overriding default variables is available; if this is your first time using docker, then you may have to preface this by running the command docker login`*

---

### `Redundancy System`
```bash
#!/bin/bash


usb='sdb1';
datafile='data';
backupfile='backup';


if [ ! -e $filepath ]; then

  sudo mkdir $filepath;

fi

sudo mount "/dev/"$usb $backupfile;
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