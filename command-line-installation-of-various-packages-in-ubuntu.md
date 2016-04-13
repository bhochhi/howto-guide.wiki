

##### Search packages
```apt-cache policy <package-name>```


##### Installing package

__Using apt-get__


__Using .tar.xz file__


__Using .deb file__

1. download .deb file.
2. run command ```sudo dpkg i <file.deb>```
3. if errors outs due to dependencies, run command ```sudo apt-get install -f``` and rerun step 2.
 

##### Install package with specific version

```sudo apt-get install packagename=2.3.5```



