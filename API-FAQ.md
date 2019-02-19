### 签名失败
- `ILLEGAL_TIMESTAMP_FORMAT`时间戳格式是否正确，YBG签名时间格式使用UTC**时间戳精确到秒**
- `ILLEGAL_TIMESTAMP`请求时间是否超时，客户端请求的时间和服务端间隔相差**15秒**则不通过
- `ILLEGAL_SIGN_TYPE`签名类型错误，YBG使用**MD5**进行签名加密