https://www.iotivity.org/documentation/linux/getting-started
    sudo apt-get update
    sudo apt-get install git-core
    sudo apt-get install scons
    sudo apt-get install ssh
G++ version 4.6.1
G++ is required to build the IoTivity stack. Download and install G++ by running the following command in your terminal window:
    sudo apt-get install build-essential g++
Additional libraries
    sudo apt-get install libglib2.0-dev scons unzip uuid-dev python-dev autotools-dev libicu-dev libbz2-dev
Download boost version 1.55
Boost C++ library is necessary to build the IoTivity stack. To download and install Boost libraries:
http://sourceforge.net/projects/boost/files/boost/1.55.0/boost_1_55_0.tar.gz/download
    tar xzvf boost_1_55_0.tar.gz
    cd boost_1_55_0/
    ./bootstrap.sh --with-libraries=system,filesystem,date_time,thread,regex,log,iostreams,program_options --prefix=/usr/local
    sudo apt-get install libboost-dev libboost-program-options-dev libboost-thread-dev uuid-dev libssl-dev libtool libglib2.0-dev libcap-dev libcurl4-openssl-dev autotools-dev autoconf
    sudo apt-get install build-essential git scons libtool autoconf valgrind doxygen wget unzip
    sudo apt-get install libboost-dev libboost-program-options-dev libboost-thread-dev uuid-dev libexpat1-dev libglib2.0-dev libsqlite3-dev libcurl4-gnutls-dev
    sudo ./b2 install
    sudo sh -c 'echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf'
    sudo ldconfig
    sudo apt-get install libboost-all-dev
Doxygen
Doxygen is a documentation generation tool used to generate API documentation for the IoTivity project. Download and install Doxygen by running the following command in your terminal window:
    sudo apt-get install doxygen
Download Iotivity:
    https://www.iotivity.org/downloads
    tar xzvf iotivity-1.3.0.tar.gz
    cd iotivity-1.3.0
scons => see instructions as following:
tinycbor (do all in the iotivity folder):
    git clone https://github.com/01org/tinycbor.git extlibs/tinycbor/tinycbor -b v0.4.1
    git clone https://github.com/ARMmbed/mbedtls.git extlibs/mbedtls/mbedtls -b mbedtls-2.4.0
scons
A) Running the samples
To run the C++ samples, make sure they are built first (see "Build the C++ samples").
1. cd iotivity-1.2.0/out/linux/x86_64/release/resource/examples
2. $ ./simpleserver
3. cd iotivity-1.2.0/out/linux/x86_64/release/resource/examples
4. $ ./simpleclient
B) Run the samples
$ export LD_LIBRARY_PATH=~/Downloads/iotivity-1.3.1/out/linux/x86_64/release
Run the c++ samples in <iotivity>/out/linux/x86_64/release/resource/examples
Run the c samples in <iotivity>/out/linux/x86_64/release/resource/csdk/stack/samples/linux
/SimpleClientServer
***IMPORTANT!!! Run in service layer with resource-encapsulation API (C++ and Resource Container in JAVA)
cd service/resource-container/bundle-java-api
mvn install -Dmaven.test.skip=true
-> Then we get Java API in iotivity-1.3.1/service/resource-container/bundle-java-api/target/bundle-api-0.1.jar
sudo gedit ~/.bashrc
Add->    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/drklrd/Downloads/iotivity-1.3.1/out/linux/x86_64/release
run example in /home/drklrd/Downloads/iotivity-1.3.1/out/linux/x86_64/release/service/resource-encapsulation/examples/linux
https://wiki.iotivity.org/_media/wiki/programmer_s_guide_resourceencapsulation_ubuntu.pdf
