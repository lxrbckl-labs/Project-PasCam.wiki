### `Installation`
```
usb="sda1";
data="data";
project="project-pascam";

pDiscordToken="";


if [ ! -e $data ]; then

   sudo mkdir $data;
   sudo docker pull lxrbckl/$project

fi


sudo mount "/dev/"$usb $filepath
sudo docker run -e discordToken=$pDiscordToken -v $data:$data $project
```
*`Why this particular method is important; explain overriding default variables is available`*


### `Redundancy System`
```

```

