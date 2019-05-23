# AWS Linux

Install dependencies:

    sudo yum groupinstall -y "Development Tools"
    sudo yum install -y git, wget
    wget https://github.com/Kitware/CMake/releases/download/v3.12.4/cmake-3.12.4-Linux-x86_64.sh
    sudo sh cmake-3.12.4-Linux-x86_64.sh --skip-license --prefix=/usr/local
