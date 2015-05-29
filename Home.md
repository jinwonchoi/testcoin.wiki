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


4.2. Stratum Proxy
Stratum protocol is using python. If you do not have python-dev installed, run the following command,
sudo apt-get install python-dev