# Notes
* This documentation is intended only for developers of the Nano Node software, and will not result in a supported configuration.  End-users are advised to use releases.
* Using docker has been recommended as a faster method of installation: https://github.com/nanocurrency/nano-node/wiki/Docker-node

**[Running node as a service](https://github.com/nanocurrency/nano-node/wiki/Running-nano_node-as-a-service)**
    
**To manage node, use [RPC commands](https://github.com/nanocurrency/nano-node/wiki/RPC-protocol) or [CLI](https://github.com/nanocurrency/nano-node/wiki/Command-line-interface)**   

***

# ArchlinuxARM 64bit
### Dependency Build Instructions

```bash
pacman -Syu  
pacman -S base-devel git gcc cmake curl wget
```

### Building static Boost

```bash
wget -O boost_1_66_0.tar.gz http://sourceforge.net/projects/boost/files/boost/1.66.0/boost_1_66_0.tar.gz/download   
tar xzvf boost_1_66_0.tar.gz   
cd boost_1_66_0   
./bootstrap.sh   
./b2 --prefix=../[boost] link=static install   
cd ..
```

### Building nano_node

```bash
git clone --recursive https://github.com/nanocurrency/nano-node.git nano_build   
cd nano_build   
cmake -DBOOST_ROOT=../[boost] -G "Unix Makefiles"   
make nano_node   
cp nano_node ../nano_node && cd .. && ./nano_node --diagnostics   
```
