## 注意事项
 - 文档中所有接口参数中出现的'symbol'，需使用交易对替换，symbol 规则：
   基础币种+计价币种。如BTC/USDT，symbol为btcusdt；ETH/BTC， symbol为ethbtc。以此类推
 - 请求需page、size参数的接口，返回值中包含 count 字段，其值为符合条件的所有数据条目数，并不代表本次返回数据条目数。