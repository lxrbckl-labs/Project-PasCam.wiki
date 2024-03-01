## `Boot Script`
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

  sudo mount $externalBackupMount $projectPath/data;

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
*` `*

## `Docker Compose`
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
*` `*

---

### `Autosave System`
```bash

```
*`RECOMMENDED`*

---

### `Redundancy System`
```bash

```
*`RECOMMENDED`*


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