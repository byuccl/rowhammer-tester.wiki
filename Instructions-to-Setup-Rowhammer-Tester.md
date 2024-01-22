The following steps are instructions on how to setup the rowhammer-tester:


1. Run the following command to install the dependencies needed: 
```
apt install git build-essential autoconf cmake flex bison libftdi-dev libjson-c-dev libevent-dev libtinfo-dev uml-utilities python3 python3-venv python3-wheel protobuf-compiler libcairo2 libftdi1-2 libftdi1-dev libhidapi-hidraw0 libhidapi-dev libudev-dev pkg-config tree zlib1g-dev zip unzip help2man
```
If you have Ubuntu 22.04 LTS, run the following command after you are done running the previous one:
```
apt install libtool libusb-1.0-0-dev pkg-config
```

2. Clone the BYUCCL rowhammer-tester directory
```
git clone --recursive https://github.com/byuccl/rowhammer-tester.git
```

3. In the rowhammer-tester directory, run ``` make deps ``` <br>
In order to build the local documentation, you will need to source the virtual environment:
``` source venv/bin/activate ``` or ``` make env``` <br> 
Install the third-party libraries: ``` pip install -r requirements.txt``` <br>
Then run the following command: ``` python -m sphinx -b html doc build/documentation/html ``` <br>

4. To check that you successfully installed everything needed: ``` make test ``` <br>

