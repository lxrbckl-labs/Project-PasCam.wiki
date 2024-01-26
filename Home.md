### `Installation`
```
usbname="sda1";
filepath="data";

discordToken="<insert>";



if [ ! -e $filepath ]; then

   sudo mkdir $filepath;
   sudo docker pull lxrbckl/project-pascam

fi


sudo mount "/dev/"$usbname $filepath
sudo docker run -e discordToken=$token -v $filepath:$filepath project-pascam
```
*`Why this particular method is important`*


### `Redundancy System`
```

```

