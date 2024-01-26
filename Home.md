### `Installation`
```
usb="sda1";
filepath="data";
project="project-pascam";

discordToken="";



if [ ! -e $filepath ]; then

   sudo mkdir $filepath;
   sudo docker pull lxrbckl/$project

fi


sudo mount "/dev/"$usb $filepath
sudo docker run -e discordToken=$discordToken -v $filepath:$filepath $project
```
*`Why this particular method is important`*


### `Redundancy System`
```

```

