Welcome to the testcoin wiki!

how to build: (history)

1.1 필수  라이브러리 설치
sudo apt-get install build-essential libboost-all-dev libcurl4-openssl-dev libdb5.1-dev libdb5.1++-dev git qt-sdk libminiupnpc-dev

2.1  testnet mode 실행명령어
./testcoind -testnet -connect=192.168.0.20 -listen -addnode=testnet.litecintools.com&



address생성 툴
https://github.com/dasher/vanitygen/downloads


4. 마이닝
4.1. cpuminer 실행명령어
./minerd -a scrypt -t 4 -s 6 -o http://127.0.0.1:9332 -O username:password

Dependencies:
	libcurl			http://curl.haxx.se/libcurl/
	jansson			http://www.digip.org/jansson/
		(jansson is included in-tree)
sudo apt-get install libcurl4-gnutls-dev

4.2. Stratum Proxy
Stratum protocol is using python. If you do not have python-dev installed, run the following command,
sudo apt-get install python-dev


===> stratum proxy는 불필요
Instructions from stratum-mining-proxy:

Installation on Linux using Git
This is advanced option for experienced users, but give you the easiest way for updating the proxy.

1.git clone git://github.com/slush0/stratum-mining-proxy.git
2.cd stratum-mining-proxy
3.sudo apt-get install python-dev # Development package of Python are necessary
4.sudo python distribute_setup.py # This will upgrade setuptools package
-> This should install stratum module -> 5.sudo python setup.py develop # This will install required dependencies (namely Twisted and Stratum libraries), but don't install the package into the system.
6.You can start the proxy by typing "./mining_proxy.py" in the terminal window. Using default settings, proxy connects to Slush's pool interface.
7.If you want to connect to another pool or change other proxy settings, type "./mining_proxy.py --help".
8.If you want to update the proxy, type "git pull" in the package directory.\



