# Chart

Chart功能即将到来。以下文档均为暂定功能，可能有变更。（手动划掉）

**咕了。**

## 创建chart

此bot即将支持创建chart活动，下面是创建chart活动的方法。
```
chart new
你好，chart！
desc 这是示例chart
start 2018-5-8
end 2018-5-20 12:00
pp 1500-3000
admin 1234567890, 2345678901
group 123456789, 23456789

map 1262832 mode 0
no fail
no ban
force hdhr
require fl
score score/5055480*acc
```

## 修改chart
修改chart的方法和创建类似
```
chart 1
desc 修改描述
no end
pp 1500-3000
admin add 654321987
group remove 123456789

no map 1262832

map 1262833 mode 0
no fail
no ban
force hdhr
require fl
score score/5055480*acc
```