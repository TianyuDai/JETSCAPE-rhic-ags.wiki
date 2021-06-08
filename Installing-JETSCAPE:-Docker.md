# Linux

> If you are on Linux, we highly recommend [Singularity](https://github.com/TianyuDai/JETSCAPE-rhic-ags/wiki/Installing-JETSCAPE#recommended-singularity).

## Install and run Docker:
1.	Install Docker: https://docs.docker.com/install/
2.	Allow your user to run docker (requires admin privileges):
```
sudo groupadd docker
sudo usermod -aG docker $USER
```
Log out and log back in.

Then shell into Docker

```
docker run -it -v ~/jetscape-docker:/home/jetscape-user --name myJetscape --user $(id -u):$(id -g) jetscape/base:v1.4
```

Create a directory called "rhic_ags_school" and CD into it.
```
mkdir /rhic_ags_school
cd /rhic_ags_school
```

Clone JETSCAPE.
```
git clone https://github.com/TianyuDai/JETSCAPE-rhic-ags
```

CD into the cloned repository.  Get external packages
```
cd JETSCAPE-rhic-ags
cd external_packages
bash get_music.sh 
cd ..
```

Create a directory called build.  CD into the build directory and build JETSCAPE.
```
mkdir build
cd build
cmake -DUSE_MUSIC=ON ../
make -j
```


