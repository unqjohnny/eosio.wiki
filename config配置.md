一、默认限制host访问：

若配置：

http-validate-host = false则可以去除限制

或者配置：

http-alias = 127.0.0.1:8888  则本地可以访问 

二、filter-on配置(https://developers.eos.io/eosio-cpp/docs/exchange-deposit-withdraw):

This tutorial depends on transaction logging from nodeos. In earlier versions of nodeos, the history plugin defaulted to logging the history of all accounts. Now, by default, the history plugin will not log transactions at all without explicitly specifying filtering. To log transactions, use the filter-on option and specify what you wish logged. The format is --filter-on <receiver>:<action>:[<actor>] (actor can be blank to get all). Add the following option to yournodeoscommand line to activate log filtering on thetokenxchangereceiver,transfer` action, for all accounts (do not forget the trailing ":"):

    --filter-on tokenxchange:transfer:
You will need to filter on each receiver that you wish to track. In this case, add the following options to nodeos:

    --filter-on tokenxchange:transfer: --filter-on scott:transfer: --filter-on eosio.token:transfer: