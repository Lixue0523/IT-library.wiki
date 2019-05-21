# 1 Main Usage

## Manage Environment
configure your env as varies, so it's easy to switch between different envs
[[src/pictures/postman/postman-manageEnvs.png]]
## configure your request
configure URL/Params/Headers/Tests if necessary.
## transfer request to "Code" at different languages
[[src/pictures/postman/postman-codes.png]]
using "Code" functions, to get code as different languages.
## Collection Runners
### configure how to run
[[src/pictures/postman/postman-runner-1.png]]
### generate report
[[src/pictures/postman/postman-runner-2.png]]
[[src/pictures/postman/postman-runner-3.png]]
### Export/Import
path: File -> Import
all your Collections can be exported as file. So it can run in other's env.
[[src/pictures/postman/postman-exports.png]]
# [key function]-Tests
## 2 Tests 
### Test support JS language
[[src/pictures/postman/postman-tests-1.png]]

```
//pm.environment.set("lwssoToken",pm.response.to.have.body("token"))
var jsonData = pm.response.json();
//pm.environment.set("lwssoToken",jsonData.get("token"))
pm.test("Successfully POST get lwssoToeken",function (){
   // pm.response.to.have.status(200);
    console.log(jsonData);
    console.log("here is pm",pm.environment);
    pm.cookies.get("XSRF-TOKEN")
   var cookieData= pm.cookies.get("JSESSIONID");
   console.log("this is cookieData: "+ cookieData);
    pm.expect(pm.response.code).to.be.oneOf([200,201]);
    //console.log(pm.environment.get("lwssoToken"));
})
```
### pm 解析
pm作为数据处理的存储即获取入口，对其深入了解，有助于postman中的Tests操作

[[src/pictures/postman/postman-test2.png]]
usage reference:
https://learning.getpostman.com/docs/postman/scripts/test_examples
#### pm.response
```
 pm.response.to.have.status(200);// equal 200
 var res=pm.response.json();//json format
pm.response.responseTime
#### pm.test
pm.test("Response time is less than 200ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(200);
});
```
### pm.expect
```
    pm.expect(pm.response.text()).to.include("itom-idm");
    pm.expect(pm.response.status).to.eql("OK");
    pm.expect(res.phase.name).to.eql("UPDATING");
```
#### pm.environment
```
var jsonData = pm.response.json();
pm.environment.set("lwssoToken",jsonData.token);

use directly as parameters in hearder/body ...
[{"key":"X-AUTH-TOKEN","value":"{{lwssoToken}}","description":"","type":"text","enabled":true}]

```
#### pm.globals
#### pm.cookies
```
   var cookieData= pm.cookies.get("JSESSIONID");
   console.log("this is cookieData: "+ cookieData);
```
## reference link
[Code path - Exported Collection](https://github.com/Lixue0523/IT-library/blob/master/src/postman/deployer-APIs.postman_collection.json)
# coming topic
## Monitors
## API documentation
## Mock servers



