# Up board software install
### cloning the repository
after successful login clone the repository:  

`git clone https://github.com/UCcsseProjects/landrov.git`

### install miniconda python version

download from:
`https://conda.io/miniconda.html`

### install numpy
make sure that miniconda is the default python version by running python in the shell

then install numpy:

```
conda install numpy
```

### prerequisites
```
sudo apt install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev gstreamer1.0-plugins-ugly gstreamer1.0-plugins-good gstreamer1.0-plugins-bad libgfortran3 libdc1394-22-dev ffmpeg libavcodec-dev libavformat-dev libavutil-dev libgphoto2-dev libavresample-dev libv4l-dev libswscale-dev
sudo apt install libglfw3-dev
sudo apt install libusb-1.0-0-dev libgl1-mesa-dev 
sudo apt install cmake htop vim tmux
```

### compiling opencv for up board with gstreamer+ffmpeg to miniconda

```
wget https://github.com/Itseez/opencv/archive/3.3.1.zip
unzip 3.3.1.zip
cd opencv-3.3.1/
mkdir build
cd build/
cmake -DWITH_CUDA=OFF -DBUILD_TIFF=ON -DBUILD_opencv_java=OFF -DWITH_OPENGL=ON -DWITH_OPENCL=ON -DWITH_IPP=ON -DWITH_TBB=ON -DWITH_EIGEN=ON -DWITH_V4L=ON -DWITH_VTK=OFF -DBUILD_TESTS=OFF -DBUILD_PERF_TESTS=OFF -DCMAKE_BUILD_TYPE=RELEASE -DBUILD_opencv_python2=OFF -DCMAKE_INSTALL_PREFIX=$(python3 -c "import sys; print(sys.prefix)") -DPYTHON3_EXECUTABLE=$(which python3) -DPYTHON3_INCLUDE_DIR=$(python3 -c "from distutils.sysconfig import get_python_inc; print(get_python_inc())") -DPYTHON3_PACKAGES_PATH=$(python3 -c "from distutils.sysconfig import get_python_lib; print(get_python_lib())") -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D INSTALL_PYTHON_EXAMPLES=ON -D INSTALL_C_EXAMPLES=OFF -D PYTHON_EXECUTABLE=~/miniconda3/bin/python -D WITH_GSTREAMER=ON -D BUILD_EXAMPLES=ON  -DENABLE_AVX=OFF .. 
```
make sure that the output contains gstreamer on.

copy cv2 files to test directory:
```
cp ./lib/python3/cv2.cpython-36m-x86_64-linux-gnu.so ../../tests/realsense/
```

### install realsense:
folow:
[link](https://github.com/IntelRealSense/librealsense/blob/master/doc/distribution_linux.md)

install python bindings for realsense:
```
cd ~
git clone https://github.com/IntelRealSense/librealsense.git
cd librealsense/
git fetch --all --tags --prune
git checkout v2.10.0 #later versions have bug when running in the up board
mkdir build
cd build/
cmake ../ -DBUILD_PYTHON_BINDINGS=bool:true
make -j2
```

note: not sure if the next is needed 
```
sudo make install
```


copy files to test folder:

```
cd ../../tests/realsense/
cp ../../librealsense/build/librealsense2.so .
cp ../../librealsense/build/wrappers/python/pyrealsense2.cpython-36m-x86_64-linux-gnu.so pyrealsense2.so
```

run the test:

```
python test.py
```



