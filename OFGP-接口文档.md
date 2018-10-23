# 网关rpc接口
本文档介绍网关提供给用户调用的rpc接口
# 通用说明
所有的接口返回都采用json格式，返回字段如下：

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| code | int | 返回码，200：正常返回，501：参数错误，502：系统错误  |
| msg | string | 错误描述 |
| data | json | 具体的数据 |

示例如下：
```
{
	code:200,
	msg:"ok",
	data:{},
}
```
# 区块和交易接口
## 1.查询当前区块
**接口名**

GET /block/current

**参数**

无

**返回**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| height | int64 | 高度 |
| id | string | 区块hashid |
| pre_id | string | 父区块hash |
| tx_cnt | int | 包含的交易个数 |
| txs | list | 交易列表 |
| time | int64 | 区块创建时间，Unix时间戳 |
| size | int | 区块大小 |
| created_used | int64 | 距上一个区块的时间 |
| miner | string | 创建区块的节点 |
示例

```
{
"code":200,
"msg":ok,
"data":{
	"height": 1,
	"id": "2cf26b3e040651f2248e5e39c5ce4da59ffb2b55a1ba1c2a74eba23513a455de",
	"pre_id": "3f9b948824850d63fddedbf1ac0e49d811ef67bed72c60453ce4f5b793c04c72",
	"tx_cnt": 1,
	"txs": [{
		"from_tx_hash": "88185d128d9922e0e6bcd32b07b6c7f20f27968eab447a1d8d1cdf250f79f7d3",
		"to_tx_hash": "88185d128d9922e0e6bcd32b07b6c7f20f27968eab447a1d8d1cdf250f79f7d3",
		"dgw_hash": "c3fceae1466ab03bca793cbb3455c3c2b9920042b78d231e12b0d9be97a71493",
		"from": "bch",
		"to": "eth",
		"time": 1530088946,
		"block": "2cf26b3e040651f2248e5e39c5ce4da59ffb2b55a1ba1c2a74eba23513a455de",
		"amount": 10,
		"to_addrs": ["88185d128d9922e0e6bcd32b07b6c7f20f27968eab447a1d8d1cdf250f79f7d3"],
		"from_fee": 1,
		"dgw_fee": 0,
		"to_fee": 0
	}],
	"time": 1530086629,
	"size": 364,
	"created_used": 10,
	"miner": "server0"
}
}
```
## 2.根据高度区间查询区块
**接口名**

GET /blocks?start={start}&end={end}

**参数**

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| start | int | 起始高度 |
| end | int | 终止高度 |

**返回**

data字段里面是区块信息列表
示例

```
{
"code":200,
"msg":ok,
"data":[
    {
	"height": 1,
	"id": "2cf26b3e040651f2248e5e39c5ce4da59ffb2b55a1ba1c2a74eba23513a455de",
	"pre_id": "3f9b948824850d63fddedbf1ac0e49d811ef67bed72c60453ce4f5b793c04c72",
	"tx_cnt": 1,
	"Txs": [{
		"from_tx_hash": "88185d128d9922e0e6bcd32b07b6c7f20f27968eab447a1d8d1cdf250f79f7d3",
		"to_tx_hash": "88185d128d9922e0e6bcd32b07b6c7f20f27968eab447a1d8d1cdf250f79f7d3",
		"dgw_hash": "c3fceae1466ab03bca793cbb3455c3c2b9920042b78d231e12b0d9be97a71493",
		"from": "bch",
		"to": "eth",
		"time": 1530088946,
		"block": "2cf26b3e040651f2248e5e39c5ce4da59ffb2b55a1ba1c2a74eba23513a455de",
		"amount": 10,
		"to_addrs": ["88185d128d9922e0e6bcd32b07b6c7f20f27968eab447a1d8d1cdf250f79f7d3"],
		"from_fee": 1,
		"dgw_fee": 0,
		"to_fee": 0
	}],
	"time": 1530086629,
	"size": 364,
	"created_used": 10,
	"miner": "server0"
}
]
}
```
## 3、根据高度查询区块
**接口名**

GET /block/height/{height}

**参数**

无，高度包含在接口URL里面

**返回**

区块信息。

## 4、根据blockID查询block
**接口名**

GET /block/blockID/{blockID}

**参数**

无

**返回**

区块信息。

## 5.根据交易id查询交易
**接口名**

GET /transaction/{txid}

**参数**

无，交易id在接口URL里面

**返回**

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| From_tx_hash | string | 源链的交易id |
| to_tx_hash | string | 目标链的交易id |
| dgw_hash | string | 网关交易id |
| from | string | 源链类型，例如bch/btc/eth |
| to | string | 目标链类型 |
| time | int64 | 交易Unix时间戳 |
| block | string | 所在区块的hashid |
| amount | int64 | 交易值 |
| to_addrs | []string | 目标链的地址列表 |
| From_fee | int64 | 源链交易的手续费 |
| dgw_fee | int64 | 网关手续费 |
| to_fee | int64 | 目标链手续费 |

示例：
```
{
"code":200,
"msg":"ok",
"data":{
	"from_tx_hash": "88185d128d9922e0e6bcd32b07b6c7f20f27968eab447a1d8d1cdf250f79f7d3",
	"to_tx_hash": "88185d128d9922e0e6bcd32b07b6c7f20f27968eab447a1d8d1cdf250f79f7d3",
	"dgw_hash": "c3fceae1466ab03bca793cbb3455c3c2b9920042b78d231e12b0d9be97a71493",
	"from": "bch",
	"to": "eth",
	"time": 1530088946,
	"block": "0c5efde1309925920e67454b3cba41acbe2245f603ac2e88d2a53a28dc6ffffd",
	"amount": 10,
	"to_addrs": ["88185d128d9922e0e6bcd32b07b6c7f20f27968eab447a1d8d1cdf250f79f7d3"],
	"from_fee": 1,
	"dgw_fee": 0,
	"to_fee": 0
}
}
```

## 6.创建区块
用于测试模式下自己通过接口创建区块，在正常运行模式下此接口无效。

**接口名**

POST /createblock

**参数**

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| from | string | 源链类型 |
| to | string | 目标链类型 |
| from_tx_hash | string | 源链交易的id |
| to_tx_hash | string | 目标链交易的id |
| amount | int64 | 交易值 |
| to_addr | string  | 目标交易的用户地址 |
| token_from | int | 源链的token类型 |
| token_to | int | 目标链的token类型 |

示例

```
{
	"data": [
		{
			"from": "bch",
			"to": "eth",
			"from_tx_hash": "1222222222",
			"to_tx_hash": "gfdsgfd",
			"amount": 1000000,
			"to_addr": "sadsdada",
			"token_from": 1,
			"token_to": 2
		},
		{
			"from": "eth",
			"to": "bch",
			"from_tx_hash": "1222222222",
			"to_tx_hash": "gfdsgfd",
			"amount": 1000000,
			"to_addr": "sadsdada",
			"token_from": 1,
			"token_to": 2
		}
	]
}
```

**返回**

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| height | int64 | 新块的高度 |
| id | string | 新块的hash |

示例:

```
{
"code":200,
"msg":"ok",
"data":{
    "height": 123,
    "id": "sdasdasd"
    }
}
```
## 7.链注册
网关合约新增一条链的支持。首先要注册链，然后才能注册这条链的token合约

**接口名**

POST /chainreg

**参数**

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| new_chain | string | 链名，例如bch |
| target_chain| string| 注册的目标链|

示例

```
{
    "new_chain": "bch",
    "target_chain: "eth"
}
```

**返回**

无

## 8.查询链注册成功后的ID
注册接口注册成功以后，需要链上执行交易打包确认之后才能最终拿到新注册的链的ID，所以整个注册过程分为注册和查询两个步骤。

**接口名**

GET /chainreg?newchain={newchain}&targetchain={targetchain}

**参数**

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| newchain | string | 链名，例如bch |
| targetchain| string| 注册的目标链|

**返回**

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| chain_id | int | 链注册成功后的ID，返回0代表仍未确认 |

示例

```
{
"code":200,
"msg":"ok",
"data":{
    "chain_id": 123,
    }
}
```

## 9.合约注册
用户可以向网关注册自己创建的token合约

**接口名**

POST /tokenreg

**参数**

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| contract_addr | string | 合约地址 |
| chain | string | 合约所在的链，例如eth |
| recept_chain | string | 接受兑换的链，例如bch |
| recept_token | int32 | 接受兑换的链的token类型，没有填0 |

示例

```
{
	"contract_addr": "addr",
	"chain": "eth",
	"recept_chain": "bch",
	"recept_token": 1
}
```

**返回**

无

## 10.查询合约注册的ID
注册接口注册成功以后，需要链上执行交易打包确认之后才能最终拿到新注册的token的ID，所以整个注册过程分为注册和查询两个步骤。

**接口名**

GET /tokenreg?chain={chain}&contractaddr={addr}

**参数**

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| chain | string | 链名，例如eth |
| contractaddr | string | 注册的合约地址 |

**返回**

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| token_id | int | token在网关里面的id，链唯一。返回0代表id仍未产生，需继续等待 |

示例

```
{
"code":200,
"msg":"ok",
"data":{
    "token_id": 123,
    }
}
```

## 11.获取铸币熔币业务的相关配置
**接口名**

GET /exconfig

**参数**

无

**返回**


| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| bch_multiaddr | string | bch多签地址 |
| btc_multiaddr | string | btc多签地址 |
| mint_fee_rate | int | 铸币的手续费，百分比单位万 |
| burn_fee_rate | int | 熔币的手续费，百分比单位万 |
| min_bch_mint_amount | int | bch铸币的最小金额 |
| min_btc_mint_amount | int | btc铸币的最小金额 |
| min_burn_amount | int | 熔币的最小金额 |

示例

```
{
"code":200,
"msg":"ok",
"data":{
    "bch_multiaddr": "address",
    "btc_multiaddr": "address",
    "mint_fee_rate": 5,
    "burn_fee_rate": 5,
    "min_mint_amount": 10000,
    "min_burn_amount": 10000
    }
}
```

## 12.获取铸币交易的payload

**接口名**

GET /mint_payload?fromchain=xxx&tochain=xxx&app=xxx&addr=xxx

**参数**

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| fromchain | string | 链名，例如bch |
| tochain | string | 链名，例如eth |
| app | int | 对应链的合约的tokenid（见合约注册接口） |
| addr | string | 对应链的账户地址，即充值地址 |

**返回**

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| payload | string | 拼接后的hex字符串，可以decode出字节流 |

示例

```
{
"code":200,
"msg":"ok",
"data":{
    "payload": "hex_payload",
    }
}
```


# 集群信息接口
## 1.获取节点列表
**接口名**

GET /nodes

**参数**

无

**返回**

节点信息：

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| ip | string | 节点IP |
| host_name | string | 节点名，仅做展示 |
| is_leader | bool | 是否leader |
| is_online | bool | 是否在线服务 |
| retired_cnt | int32 | 被替换掉leader的次数 |
| eth_height | int64 | 监听到的eth的高度 |
| bch_height | int64 | 监听到的bch的高度 |
| btc_height | int64 | 监听到的btc的高度 |

示例
```
{
"code":200,
"msg":"ok",
"data":[{
	"ip": "127.0.0.1",
	"host_name": "server0",
	"is_leader": true,
	"is_online": true,
	"fired_cnt": 0,
	"eth_height": 3,
	"bch_height": 2,
	"btc_height": 1
}]
}

```

# 网关多签地址的token分配方案
多签地址的资产由网关共同保管，网关需要提供一种方案来分配和管理这部分资产。初步方案是分配明细由线下商定，商定完成之后，通过网关的rpc把分配明细传给网关（add_proposal），再由leader来执行(exec_proposal)。

## 新增一个分配提议
**接口名**

POST /proposal

**参数**

| 参数名 | 类型 | 说明 |
| --- | --- | --- |
| chain | string | 链名 |
| id | string | 提案的唯一标识，一轮提案所有节点的id必须相同 |
| data | list | 提议的数据列表，下面字段为列表里面的信息 |
| address | string | 分配的目标地址（比如BCH地址） |
| amount | float | 目标地址对应的金额 |

示例：

```
{
	"data": [
		{"address": "bchreg:xxxxxxxxxxxxxxx", "amount": 1.5},
		{"address": "bchreg:aaaaaaaaaaaaaaa", "amount": 2.3},
		...
	],
	"chain": "bch",
	"id": "proposal-id",
}
```

**返回**

无

## 获取指定id的proposal详情
**方法名**

GET /proposal/:proposal_id

**参数**

无

**返回**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| create_time | datetime | 提案的创建时间 |
| status | int | 提案的当前状态，1: 新建，2：执行中，3：执行成功，4：执行失败 |
| proposal | dict | 详情列表，具体字段如下 |
| chain | string | 链名 |
| id | string | proposal id |
| data | list | 提案的具体内容 |
| address | string | 分配的地址 |
| amount | float | 分配的金额 |

示例

```
{
    "code": 200,
    "msg": "ok",
    "data": {
        "proposal": {
            "data": [
                {
                    "address": "bchreg:qpk4spglttdjnvc97a85r7vt8xk57dw2sgaaxaudvj",
                    "amount": 10000000
                }
            ],
            "chain": "bch",
            "id": "20181022-2"
        },
        "create_time": "2018-10-22T16:29:52.485893247+08:00",
        "status": 3
    }
}
```

## 获取所有proposal
**方法名**

GET /proposallist

**参数**

无

**返回**

基本同上，data里面是proposal列表，示例如下：

```
{
    "code": 200,
    "msg": "",
    "data": 
    [
        {
        "proposal": {
            "data": [
                {
                    "address": "bchreg:qpk4spglttdjnvc97a85r7vt8xk57dw2sgaaxaudvj",
                    "amount": 10000000
                }
            ],
            "chain": "bch",
            "id": "20181022-2"
            },
            "create_time": "2018-10-22T16:29:52.485893247+08:00",
            "status": 3
        },
        {...}
    ]
}

```

## 删除指定proposal
**方法名**

DELETE  /proposal/:proposal_id

**参数**

无

**返回**

无

## 执行指定的proposal
注意：只有当大多数节点都成功执行了相同的add proposal，此proposal才能被成功执行。

**方法名**

POST /execproposal/:proposal_id

**参数**

无

**返回**

无