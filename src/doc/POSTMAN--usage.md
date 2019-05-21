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

# [key function]-Tests
## 2 Tests Language
- js 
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
[[src/pictures/postman/postman-test2.png]]
 ```
    https://unpkg.com/mermaid@7.1.0/dist/
```
attached: picture using Mermaid Live Editor
```mermaid
graph TD
    pm-->pm.response;
    pm-->pm.environment;
    pm-->pm.globals;
    pm-->pm.cookies;
    pm-->pm.test;
```
pm作为数据处理的存储即获取入口，对其深入了解，有助于postman中的Tests操作

```
pm.test("Content-Type is present", function () {
    pm.response.to.have.header("Content-Type");
});
```
pm.environment
pm.globals
pm.cookies


## reference link
https://learning.getpostman.com/docs/postman/scripts/test_examples

