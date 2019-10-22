#### 调用URL

[/getPuzzySearch.json]()

#### 调用方法
POST

#### 权限
所有 API Key 都可以调用本 API。

#### 请求参数

|  是否必选  | 参数名 | 类型 | 参数说明 |
| --- | --- | --- | --- |
|  必选 |  languageId| int| 所需查询的词典ID（固定为115）|
|  必选 |  frontLimitValue| int| 查询起始条数|
|  必选 |  lastLimitValue| Int | 查询终止条数|
|  必选 |  word| String | 待查的世界语单词|

#### 返回值说明

|  字段  | 类型 | 说明 | 
| --- | --- | --- |
|  id| int| 释义的id|
|  languageId| int| 词典ID（固定为115）|
|  word| String | 单词对应在词典id为115的解释|
|  esperanto| String | 请求的世界语|
|  lastmodifytime| timestamp| 最后一次修改的时间戳|

####  请求示例
##### 成功返回示例:

```
# POST >> http://ip:port/getPuzzySearch.json?languageId=115&frontLimitValue=0&lastLimitValue=10&word=saluton
{
    "code": 0,
    "message": "",
    "data": [
        {
            "id": 311273,
            "languageId": 115,
            "word": "你好",
            "esperanto": "saluton",
            "nature": null,
            "creatTime": null,
            "lastmodifytime": 1567958400000,
            "remark": null,
            "frontLimitValue": null,
            "lastLimitValue": null,
            "countNumber": null
        },
        {
            "id": 311274,
            "languageId": 115,
            "word": "用于口语中表示敬礼致敬的意思",
            "esperanto": "saluton",
            "nature": null,
            "creatTime": null,
            "lastmodifytime": 1567958400000,
            "remark": null,
            "frontLimitValue": null,
            "lastLimitValue": null,
            "countNumber": null
        },
        {
            "id": 516900,
            "languageId": 115,
            "word": "您好",
            "esperanto": "saluton",
            "nature": null,
            "creatTime": null,
            "lastmodifytime": 1571241600000,
            "remark": null,
            "frontLimitValue": null,
            "lastLimitValue": null,
            "countNumber": null
        }
    ]
}
```