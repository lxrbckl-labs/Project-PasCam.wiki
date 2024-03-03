### `Boot Script`
```bash
#!/bin/bash


externalDataMount="/dev/sda1";
externalBackupMount="/dev/sdc1";

projectPath="/home/highlander/PasCam";


# check if external data #
if [ -n "$externalDataMount" ]; then

  sudo mount $externalDataMount $projectPath/data;

fi


# check if external backup #
if [ -n "$externalBackupMount" ]; then

  sudo mount $externalBackupMount $projectPath/backup;

fi


if [ ! -d "$projectPath/data" ]; then

  sudo mkdir $projectPath/data;

fi


if [ ! -d "$projectPath/backup" ]; then

  sudo mkdir $projectPath/backup;

fi


sudo docker-compose -f $projectPath/docker-compose.yaml pull;
sudo docker-compose -f $projectPath/docker-compose.yaml up;
```
*`REQUIRED`*

### `Docker Compose`
```yaml
version: '3.8'

services:
  pascam:
    restart: "no"
    image: lxrbckl/project-pascam:latest
    environment:
      - discordToken=

      - guildId=
      - channelId=
      - applicationId=

      - maxMembers=15
      - dataFilePath=/data/

    volumes:
      - /path/on/host:/app/data
```
*`REQUIRED`*

---

### `Autosave System`
```bash
#!/bin/bash


sleepAmount=2;

externalDataMount=;
externalBackupMount=;

projectPath=;


# check if external data #
if [ -n "$externalDataMount" ]; then

  sudo umount $projectPath/data;
  sleep $sleepAmount;
  sudo mount $externalDataMount $projectPath/data;

fi


# check if external backup #
if [ -n "$externalBackupMount" ]; then

  sudo umount $projectPath/backup;
  sleep $sleepAmount;
  sudo mount $externalBackupMount $projectPath/backup;

fi
```
*`RECOMMENDED`*

### `Backup System`
```bash
#!/bin/bash


sleepAmount=2;
externalBackupMount=;
projectPath=;


if [ -n "$externalBackupMount" ]; then

  sudo cp -r $projectPath/data/* $projectPath/backup;

  sudo umount $projectPath/backup;
  sleep $sleepAmount;
  sudo mount $externalBackupMount $projectPath/backup;

fi
```
*`RECOMMENDED`*

### `Reload System`
```bash
#!/bin/bash


projectPath=;


sudo rm -r $projectPath/data/*
sudo cp -r $projectPath/backup/* $projectPath/data/
```
*`MANUAL`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-pascam/general)