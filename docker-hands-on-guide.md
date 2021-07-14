### source
[docker-hands-on-guide](http://dreamcloud.artark.ca/docker-hands-on-guide-how-to-map-local-folder-to-docker-container-on-windows/)
Assume you work on windows on daily base, want to get benefit from docker container using docker toolbox for test and dev purpose.

### run docker container on windows
data volume mapping and mounting is most confuse part when run docker container on windows, there are 2 stages map/mount involved here:

virtualbox build in share folder feature: it mount win local folder to docker host vm
docker client mapping docker host vm local folder to container
these are key facts for 2 stages mapping:
1) virtualbox sharing from win host to docker host, default share folder:
c/Users to C:\Users
2) the sharing path should be exactly same on win host and docker host

let’s have a look examples.

### USE CASE 1 - mapping win local work folder under C:\Users to docker container

````in msys bash
$ cd /c/Users/USERNAME/mount/
there is README.md there,
$ cat README.md
test docker volume , mount from msys local folder to docker container
````
we want to mount win local folder to container /code, and verify mounting:
````
$ echo $PWD
````
/c/Users/USERNAME/mount
````
$ docker run -it -v /$PWD:/code -w //code busybox ash -c 'pwd;ls -ltr;cat README.md'
````
total 1
-rwxrwxrwx    1 1000     staff           71 Sep 10 18:29 README.md
test docker volume , mount from msys local folder to docker container
