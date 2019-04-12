DRAFT

Notes on getting started using a virtualbox VM running Ubuntu.

Perquisite for compiling ADCIRC:
1. sudo apt-get install -y gfortran
2. sudo apt-get install -y libnetcdff-dev
3. Build and Install OpenMPI

wget https://www.open-mpi.org/software/ompi/v1.8/downloads/openmpi-1.8.1.tar.gz
tar -xvf openmpi-1.8.1.tar.gz
cd openmpi-1.8.1
./configure --prefix="/home/$USER/opt/openmpi-1.8.1"
#make
#sudo make install