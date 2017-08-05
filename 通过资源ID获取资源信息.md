**通过资源ID获取资源信息**
###### 接口功能
> 通过资源ID获取资源信息

###### 支持格式
> JSON

###### HTTP请求方式
> GET

###### 请求参数
> |参数|必选|类型|说明|
* |id  |true |int |应用ID                               |

###### 返回字段
```
{
    "header": {
        "code": 0,  --> int | 错误代码。
        "msg": ""   --> string | 错误信息。code=0，msg为空
    },
    "body": {
        "endPage": {   -->结束页内容
            "image": "http://image",-->中间图片地址
            "imageWeb": "http://www.baidu.com",  -->图片链接地址，空值表示未设置
            "title": "北京地震局", -->标题文字
            "titleWeb": "http://www.163.com", -->标题链接
            "btn": "点我！点我！",  -->按钮文字
            "btnWeb": "http://www.qq。com" -->按钮链接地址，控制表示未设置
        },
        "appId": 1,  --> int | 用户ID。
        "appName": "测试一个APP",  --> string | 应用名称。
        "record": "123123456",  --> string | 识别码。
        "createTime": "1496322105",  --> string | 应用创建时间。
        "updateTime": "1498482123",  --> string | 应用更新时间。
        "author": "孙凯",  --> string | 创建者名称。
        "authorId": 1,  --> int | 创建者ID。
        "release": 0,  --> int | 发布方式，0=demo，1=正式
        "desc": "这是一个测试的APP",  --> int | 应用描述。
        "appTypeId": 0,  --> int | 应用分类id。
        "appTypeName": "北京地震局",  --> int | 应用分类名称。
        "recordUrl": "http://116.62.168.54:6000//123.png",  --> string | 识别图片url地址。
        "auth": 1,  --> int | 授权id，0=官方，其他id为授权学校id。
        "authName": "金鸡湖学校",  --> string | 授权方名称。
        "expandUrl": "http://www.baidu.com", --> string | 知识扩展网址
        "expandLogo": "", --> string | 知识扩展图标
        "resources": [  --> list | 资源列表。
            {
                "type": 2,  --> int | 资源类型。1=图片，2=视频，3=ISO，4=z安卓
                "expire": 1,  --> int | 过期类型，1=永久，2=时间段。
                "start": "1500669564",  --> string | 资源有限开始时间戳。
                "end": "1500669564",  --> string | 资源结束时间戳。
                "md5": "1234567890",  --> string | 资源MD5。
                "size": 150,  --> int | 资源大小。
                "resourceUrl": "http://116.62.168.54:6000/video.mp4"  --> string | 资源下载地址。
            },
            {
                "type": 3,
                "expire": 2,
                "start": "1498485302",
                "end": "1498917303",
                "md5": "1234567980",
                "size": 200,
                "resourceUrl": "http://116.62.168.54:6000/BigBuckBunny_720p30.mp4.zip"
            },
            {
                "type": 4,
                "expire": 2,
                "start": "1499003714",
                "end": "1499608524",
                "md5": "1234567890",
                "size": 110,
                "resourceUrl": "http://116.62.168.54:6000/Cube.assetbundle.zip"
            }
        ]
    }
}