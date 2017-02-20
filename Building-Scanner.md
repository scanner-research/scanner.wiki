To use Scanner, you either need to build it yourself or use one of our [Docker images](https://hub.docker.com/r/scannerresearch/scanner/). See the [Quick start](https://github.com/scanner-research/scanner#quick-start) for using Docker. Otherwise, follow the steps below to build from the project source.

## 1. Installing out-of-tree dependencies

Scanner requires the following packages:
* [CMake](https://cmake.org/download/) >= 3.2.0
* [Python](https://www.python.org/downloads/) 2.7
* [protobuf](https://github.com/google/protobuf) >= 3.0.0
* [glog](https://github.com/google/glog) >= 0.3.0
* [ffmpeg](http://ffmpeg.org/download.html) >= 3.0.2
* [gRPC](https://github.com/grpc/grpc) 1.0.0
* [aws-sdk-cpp](https://github.com/aws/aws-sdk-cpp) >= 1.0.71

Scanner optionally requires:
* [CUDA](https://developer.nvidia.com/cuda-downloads) >= 8.0

Scanner Python requires:
* numpy
* scipy
* protobuf
* toml
* enum34
* grpcio

The Scanner stdlib optionally requires:
* [OpenCV](https://github.com/opencv/opencv) >= 3.2.0
* [Caffe](https://github.com/bvlc/caffe) 
* [Halide](https://github.com/halide/Halide)
* [OpenFace](https://github.com/scanner-research/OpenFace.git)

Installing these packages varies vastly based on your OS, and often requires installing many other dependencies. We document this process for a small number of platforms in our [scanner-docker](https://github.com/scanner-research/scanner-docker/) repository. Look at `<your-os>/Dockerfile` for what commands to run. Currently, we support:

* Ubuntu 16.04

## 2. Installing in-tree dependencies

First, clone the repo:

```bash
git clone https://github.com/scanner-research/scanner && cd scanner
export SCANNER_DIR=`pwd`
```

Then to build the in-tree dependencies:

```bash
cd ${SCANNER_DIR}/thirdparty && mkdir build && cd build
cmake .. && make -j`nproc`
```

## 3. Building the main project

Lastly, we need to build the project proper.

```bash
cd ${SCANNER_DIR} && mkdir build && cd build
cmake -D BUILD_IMGPROC_OPS=ON ..
make -j`nproc`
```
Once the project is built, head over to [Getting started](Getting-started) to learn how to use Scanner. 
