# Building FigureGen Dependencies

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
```