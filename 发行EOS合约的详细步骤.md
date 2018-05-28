本文简要介绍了发行eos合约的基本步骤

## 1、部署

部署我是使用docker部署的，docker.yml如下(来源https://github.com/EOSIO/eos/tree/master/Docker)：
```
version: "3"

services:
  nodeosd:
    image: eosio/eos:latest
    command: /opt/eosio/bin/nodeosd.sh
    hostname: nodeosd
    ports:
      - 8888:8888
      - 9876:9876
    expose:
      - "8888"
    volumes:
      - nodeos-data-volume:/opt/eosio/bin/data-dir

  keosd:
    image: eosio/eos:latest
    command: /opt/eosio/bin/keosd
    hostname: keosd
    links:
      - nodeosd
    volumes:
      - keosd-data-volume:/opt/eosio/bin/data-dir

volumes:
  nodeos-data-volume:
  keosd-data-volume:
```

## 2、本地发行合约

docker安装成功后，进入nodeosd的docker内部，所有的操作，都是基于cleos完成的。
#### 2.1创建钱包
命令：
```
cleos wallet create -n testwallet
```
返回：
```
Creating wallet: testwallet
Save password to use in the future to unlock this wallet.
Without password imported keys will not be retrievable.
"PW5JW1*************CttHbtJQy"
```
最后一行表示钱包的密码，可以用于解锁
不加_-n_参数会创建一个默认钱包

#### 2.2 创建测试账户testcurrency
为货币合约创建一个账户testcurrency，首先生成两组key，分别对应OwnerKey和ActiveKey
命令：
```
cleos create key

```
返回：
```
Private key: 5KkZ9******vZU8w  (private key)
Public key: EOS8WXnwKyaV9zbVoh4aNPL5FrTjuPJkhiBPxfq95iWzCLyEr6t1g (publick key)
```
继续使用_cleos create key_创建一个key，作为active key。刚刚那个作为owner key