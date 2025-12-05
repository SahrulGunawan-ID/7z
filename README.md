# 7z
7z Build Static Alpine

# Download
````
wget https://github.com/ip7z/7zip/releases/download/24.08/7z2408-src.tar.xz
````
# Extrack Files
````
tar -xf 7z2408-src.tar.xz
````

# Goto Folder
````
cd CPP/7zip/Bundles/Alone2
````

# Build
````
make -f makefile.gcc -j4 LDFLAGS="-static"
````
