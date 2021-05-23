# Building FigureGen Dependencies

## GDAL

Download and build gdal (this example was executed on my desktop machine inside the container generated from the image built by `cloud/Dockerfiles/Dockerfile.dev`):
```
cd /work
curl -O https://asgs-static-assets.sfo2.digitaloceanspaces.com/lib/gdal-2.3.1.tar.gz
tar xvzf gdal-2.3.1.tar.gz
cd gdal-2.3.1
./configure --prefix=/work/opt/default
make
make install
gdalinfo --version # smoke test
    GDAL 2.3.1, released 2018/06/22
which gdalinfo 
    /work/opt/default/bin/gdalinfo
```
The gdal library is optionally used by GMT. I will try to build GMT without it to see if we can get away with it. 

## GMT

Download and build GMT (this example was executed on my desktop machine inside the container generated from the image built by `cloud/Dockerfiles/Dockerfile.dev`):
```
curl -O https://asgs-static-assets.sfo2.digitaloceanspaces.com/lib/gmt-4.5.18-src.tar.bz2
curl -O https://asgs-static-assets.sfo2.digitaloceanspaces.com/lib/gmt-4.5.18-non-gpl-src.tar.bz2
curl -O https://asgs-static-assets.sfo2.digitaloceanspaces.com/lib/gshhg-gmt-2.3.7.tar.gz
tar xvjf gmt-4.5.18-non-gpl-src.tar.bz2
tar xvjf gmt-4.5.18-src.tar.bz2
tar xvzf gshhg-gmt-2.3.7.tar.gz
cd gmt-4.5.18
export GMT_SHAREDIR=/work/gshhg-gmt-2.3.7
./configure --prefix=/work/opt/default --enable-shared --enable-triangle --disable-mex --disable-xgrid --enable-flock
make
make install-gmt
make install-data
which gmtset
    /work/opt/default/bin/gmtset
```