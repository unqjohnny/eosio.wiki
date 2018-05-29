本文简要介绍了发行eos合约的基本步骤 

本人也是从零开始学，有问题麻烦及时指出。 非常感谢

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
不加 -n 参数会创建一个默认钱包

#### 2.2 创建测试账户testcurrency
为货币合约创建一个账户testcurrency，首先生成两组key，分别对应OwnerKey和ActiveKey

命令：
```
cleos create key

```
返回：
```
Private key: 5KkZ9******vZU8w  (private key)
Public key: EOS8WXnwKyaV9zbVoh4aNPL5FrTjuPJkhiBPxfq95iWzCLyEr6t1g (public key)
```
继续使用cleos create key创建一个key，作为ActiveKey。刚刚那个作为OwnerKey

#### 2.3 将key倒入到钱包testwallet
命令:
```
cleos wallet import -n testwallet 5KkZ****GLvZU8w  // (private ownerKey)
cleos wallet import -n testwallet 5Kef****QZx   //(private activateKey)
```
以上若返回：imported private key for:xxx 表示成功 

**说明**在执行命令过程中可能会有Wallet is locked: testwallet的情况，输入以下命令解锁
```
cleos wallet unlock -n testwallet --password  PW5*******btJQy --unlock-timeout 3600
//其中password就是创建钱包时候返回的password，unlock-timeout为失效时间，单位秒
```
#### 2.4 创建账户testcurrency
接下来，用cleos create account命令，创建账户testcurrency
```
cleos create account eosio testcurrency <public OwnerKey> <public ActiveKey>
```
返回：
```
#         eosio <= eosio::newaccount            {"creator":"eosio","name":"testcurrency","owner":{"threshold":1,"keys":[{"key":"EOS8XJ5yAQbACLAoy2Te...
warning: transaction executed locally, but may not be confirmed by the network yet
```
表示创建成功，使用
```
cleos get account testcurrency
```
会看到如下返回：
```
privileged: false
permissions: 
     owner     1:    1 EOS8WXnwKyaV9zbVoh4aNPL5FrTjuPJkhiBPxfq95iWzCLyEr6t1g
        active     1:    1 EOS6553Pzdpy63USvpTnscHEmyKqyuNAAw2hhRmS5d4wJBLzvx8hA
memory: 
     quota:        -1 bytes  used:      2.66 Kb   

net bandwidth: (averaged over 3 days)
     used:                -1 bytes
     available:           -1 bytes
     limit:               -1 bytes

cpu bandwidth: (averaged over 3 days)
     used:                -1 us   
     available:           -1 us   
     limit:               -1 us   

 
```
上面owner和active分别是我们创建时候的传入的 public-OwnerKey public-ActiveKey

#### 2.5 使用账户testcurrency上传合约
在上传合约前，确认一下当前是否有合约：
```
cleos get code testcurrency
```
返回：
```
code hash: 0000000000000000000000000000000000000000000000000000000000000000  //全为0表示没有合约
```

使用docker里面自带的合约代码上传合约（合约在安装目录的contracts下面，例如我的是/opt/eosio/bin/data-dir/contracts）：
```
cleos set contract testcurrency /opt/eosio/bin/data-dir/contracts/eosio.token
```
返回：
```
#         eosio <= eosio::setcode               {"account":"testcurrency","vmtype":0,"vmversion":0,"code":"0061736d01000000017e1560037f7e7f0060057f7e7e7f7f...
#         eosio <= eosio::setabi                {"account":"testcurrency","abi":"0e656f73696f3a3a6162692f312e30010c6163636f756e745f6e616d65046e616d65050874...
warning: transaction executed locally, but may not be confirmed by the network yet
```

此时若再次运行`cleos get code testcurrency`会返回： 

`code hash: 641f336aa1d08526201599c3c0ddb7a646e5ac8f9fd2493f56414d0422a0f957`

#### 2.6 发行你的EOS代币
上传好code后，接下来就可以发行你的EOS代币了，假设代币名字为ABC，那么使用如下命令：
```
cleos push action testcurrency create '{"issuer":"testcurrency","maximum_supply":"1000000.0000 ABC","can_freeze":"0","can_recall":"0","can_whitelist":"0"}' --permission testcurrency@active
```
返回:
```
warning: transaction executed locally, but may not be confirmed by the network yet
```
然后接着发行1000ABC到testcurency账号：
```
cleos push action testcurency issue '{"to":"testcurency","quantity":"1000.0000 ABC","memo":""}' --permission testcurrency@active
```
查看余额：
```
cleos get table testcurency testcurency accounts
```
返回：
```
{
  "rows": [{
      "balance": "1000.0000 ABC"
    }
  ],
  "more": false
}
```

#### 2.7 转账测试
接下来，我们转移100ABC到eosio账号
```
cleos push action testcurency transfer '{"from":"testcurency","to":"eosio","quantity":"100.0000 ABC","memo":"test transfer"}' --permission testcurency@active
```
返回：
```
#         testcurency <= testcurency::transfer              {"from":"testcurency","to":"eosio","quantity":"100.0000 ABC","memo":"test transfer"}
#         eosio <= testcurency::transfer              {"from":"testcurency","to":"eosio","quantity":"100.0000 ABC","memo":"test transfer"}
```
接下来查看eosio余额 `cleos get table testcurency eosio accounts` 

返回：
```
{
  "rows": [{
      "balance": "100.0000 ABC"
    }
  ],
  "more": false
}
```
说明eosio账号已经有了100ABC