To use Scanner, you either need to build it yourself or use one of our [Docker images](https://hub.docker.com/r/wcrichto/scanner/). See the [Quick start](https://github.com/apoms/scanner#quick-start) for using Docker. Otherwise, follow the steps below to build from the project source.

## 1. Installing out-of-tree dependencies

First, install the following dependencies via the appropriate package manager.

### OS X Dependencies
```bash
brew install openssl curl webp homebrew/science/opencv3 ffmpeg mpich
```
### Ubuntu Dependencies
Ideally `libav*` of at least 3.x.x

```bash
sudo apt-get install -y libssl-dev libcurl3-dev liblzma-dev libprotobuf-dev protobuf-compiler \
     libeigen3-dev libgflags-dev libgoogle-glog-dev libatlas-base-dev libsuitesparse-dev \
     libx264-dev libavcodec-dev libavresample-dev libavformat-dev libavfilter-dev ffmpeg \
     libbpng-dev libjpeg-dev libbz2-dev libboost-all-dev cmake
```

### Python dependencies

```bash
pip install numpy protobuf toml youtube-dl scipy scikit-learn scikit-image \
    enum34 matplotlib
```

### Manual install dependencies

You will also (probably) need to manually install the following packages:

* [OpenCV](https://github.com/opencv/opencv) (2.4.x or 3.x, 3.x preferred) built with [opencv_contrib](https://github.com/opencv/opencv_contrib/).
* [Caffe](http://caffe.berkeleyvision.org/)

## 2. Installing in-tree dependencies

Next, you need to clone the repo:

```bash
git clone https://github.com/apoms/scanner && cd scanner
export SCANNER_DIR=`pwd`
```

Then to build the in-tree dependencies:

```bash
cd thirdparty && mkdir build && cd build
cmake -D CMAKE_BUILD_TYPE=Release ..
make -j
```

## 3. Building the main project

Lastly, we need to build the project proper.

```bash
cd $SCANNER_DIR
mkdir build && cd build
cmake -D PIPELINE_FILE=../scanner/pipelines/knn_pipeline.cpp ..
make -j
```
Once the project is built, head over to [Getting started](Getting-started) to learn how to use Scanner. 

To build the Scanner results server/web UI (not necessary for primary functionality), continue on below.

## Building the results server
Enable the CMake flag `-DBUILD_SERVER=ON`.

### OS X Dependencies
#### Installing Folly
https://github.com/facebook/folly

Last I checked, the Homebrew formula does not work correctly with proxygen.
#### Installing Wangle
https://github.com/facebook/wangle
#### Installing Proxygen
https://dalzhim.wordpress.com/2016/04/27/compiling-facebooks-proxygen-on-os-x/

### Ubuntu Dependencies

#### Installing Proxygen
https://github.com/facebook/proxygen
```
git clone https://github.com/facebook/proxygen
cd proxygen/proxygen
sudo ./deps.sh && sudo ./reinstall
```

## Building UI

### Ubuntu
```
sudo apt-get install npm nodejs
sudo ln -s `which nodejs` /usr/bin/node
cd www
npm install
./node_modules/webpack/bin/webpack.js
```

### OS X
```
brew install npm
cd www
npm install
./node_modules/webpack/bin/webpack.js
```