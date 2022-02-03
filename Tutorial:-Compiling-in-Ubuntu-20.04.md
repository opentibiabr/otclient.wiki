# Installing otclient

First install required development packages using apt-get

```sh
sudo apt install -y build-essential cmake git
sudo apt install -y libboost-all-dev libphysfs-dev liblua5.1-dev libssl-dev
sudo apt install -y libglew-dev libvorbis-dev libopenal-dev zlib1g-dev
```

and if you are using 18.04, you may also need `sudo apt-get install -y libogg-dev`

Get the sources, compile and run

```sh
git clone git://github.com/mehah/otclient.git
cd otclient && mkdir build && cd build
cmake ..
make
```

## Common Ubuntu problems:

### libphysfs.a

If you have any error about missing libphysfs.a at the end of the make process, then do install physfs manually like this:

```sh
sudo apt install -y libncurses5-dev
git clone https://github.com/icculus/physfs.git
cd physfs; git checkout stable-3.0; mkdir build; cd build
cmake ..
make
sudo make install
```

Remove dependencies if you wish:
```sh
cd ../..; rm -fr physfs
sudo apt autoremove -y libncurses5-dev
```

* Try again. If the problem persist then do:
```sh
sudo mv /usr/local/lib/libphysfs.a /usr/lib/x86_64-linux-gnu/.
```


### libvorbis.a

If you have any error about libvorbis.a at the end of the make process, then remove everything and run `cmake` with these arguments:
```sh
cd build;
rm -fr *;
cmake .. -DVORBISFILE_LIBRARY:FILEPATH=/usr/lib/x86_64-linux-gnu/libvorbisfile.so -DVORBIS_LIBRARY:FILEPATH=/usr/lib/x86_64-linux-gnu/libvorbis.so
```

## Run the client

Once the make process has finished correctly, you can just execute `otclient` file inside the build folder.

```
./otclient
```

## Updating

After any modification or `git pull`, just execute `make` again to recompile.
If there have been any cmake modifications, you might need to execute the `cmake` command again too.

## Tips
If you want to speed up the make process and you have multiple cores, you can use -j to build using multiple cores.

For example, to build using 8 cores:
```sh
make -j8
```