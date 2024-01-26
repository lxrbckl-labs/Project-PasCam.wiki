### `Installation`
```
usbname="sda1";
filepath="data";

discordToken="OTc2NDA4NzUwMDcwMDU0OTQz.GG3EBk.cefwbv-r9RZNE5CAIVa-0DG-L7qNq7C0EqfOrI";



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

