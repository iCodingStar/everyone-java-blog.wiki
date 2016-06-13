### 用户注册接口

**地址：**
 > /WebUser/Register

**方法：**
 > POST

**是否需要登录：**
 > 否

**参数说明：**

| 参数名称 | 是否必选 | 参数类型 | 参数描述 |
| :---: | :---: | :---: | :---: |
| username | 是 | string | 用户名，最少6个字符，最多30个字符。必须由数字、字母和下划线组成 |
| password | 是 | string | 密码，最少6个字符，最多30个字符。必须由数字、字母和下划线组成 |

**请求示例：**

```
curl -d 'username=zuoxiaolong&password=123456' '/WebUser/Register'
```

**返回值说明：**

| 参数名称 | 是否必选 | 参数类型 | 参数描述 |
| :---: | :---: | :---: | :---: |
| token | 是 | string | 用户的token |

**返回示例：**

```json
{"code":200,"message":"操作成功","data":"djjhhada2123sd/=="}
```