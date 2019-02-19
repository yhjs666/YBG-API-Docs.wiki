1.请求URL：http://ybg.one/m/kline/{symbol}/{type}/{size}

2.请求类型：GET

3.请求参数：

| 参数           | 类型          | 描述           | 示例     |    
|:-------------:|:-------------:| :-------------------------:| :---------:|
| symbol        | String        | 交易对名称，ETHZC、BTCZC      |ETHZC     |   
| type     | String          | K线周期类型，1min、5min、15min、30min、60min、1day、1mon、1week   |1min|
| size          | Integer        | 获取数据数量，1、10、100、100 |1 |

4.返回参数

| 参数           | 类型          | 描述           | 示例     |    
|:-------------:|:-------------:| :------------:| :---------:|
| success        | boolean        | 请求状态true成功，false失败      |true     |   
| data        | array              |    k线数据 |略|

5.请求成功
```
{
  "success": true,
  "data": {
    "lines": [
      [
        1540863480000,
        800,
        800,
        800,
        800,
        0
      ]
    ]
  }
}
```
6.请求失败
```
{
  state: -1,
  msg: "参数类型不正确"
}
```