### `Installation`
```
usb="sda1";
filepath="data";
project="project-pascam";

pDiscordToken="";


if [ ! -e $filepath ]; then

   sudo mkdir $filepath;
   sudo docker pull lxrbckl/$project

fi


sudo mount "/dev/"$usb $filepath
sudo docker run -e discordToken=$pDiscordToken -v $filepath:$filepath $project
```
*`Why this particular method is important; explain overriding default variables is available`*


### `Redundancy System`
```

```

