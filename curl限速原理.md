

## 二.curl-7.57.0 限速原理

```markdown
* cursize         在now时间点，下载的总数据量(单位：字节)
* startsize       在start这个时间点的下载数据量(单位：字节)
* limit           限制的速度(单位：字节/秒)
* start           某个时间段的开始时间
* now             当前时间点
```

