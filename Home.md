# Postman

# POSTMAN

## Neman

* SSL Verification Certification
![](https://github.com/daniel-qa/Api-Testing/blob/main/PIC/Postman_SSL%20Verification%20Certification.png?raw=true)

### 報表

報表是測試很重要的東西，newman本身也有2個預設的匯出格式
```
json
junit (XML)
```
使用匯出報表的指令為 -r ，以下為範例
```
newman run "collection path" -r json
```
如果要一次匯出 2 種格式的報表則用 "," 做分隔，以下為範例
```
newman run "collection path" -r json,junit
```

* EX
```
newman run Core_API2_account_cn.postman_collection.json  -r html,cli 

C:\Users\qa\AppData\Roaming\npm\newman run Core_API2_account_cn.postman_collection.json  -r html,cli 

```



## 斷言 
[Test Sample](https://learning.postman.com/docs/writing-scripts/script-references/test-examples/)

* [Testing status codes](https://learning.postman.com/docs/writing-scripts/script-references/test-examples/#testing-status-codes)

Testing status codes
Test for the response status code:
```
pm.test("Status code is 201", () => {
  pm.response.to.have.status(201);
});
```

*  Exam
```
const jsonData = pm.response.json();
pm.test("Test data type of the response", () => {
  pm.expect(jsonData).to.be.an("object");
  pm.expect(jsonData.id_token).to.be.a("string");
  pm.expect(jsonData.expires_in).to.be.a("string");
  pm.expect(jsonData.error).to.be.undefined;  
});
```


###　Asserting a value type

檢查　type 

Test the type of any part of the response:
```
/* response has this structure:
{
  "name": "Jane",
  "age": 29,
  "hobbies": [
    "skating",
    "painting"
  ],
  "email": null
}
*/
const jsonData = pm.response.json();
pm.test("Test data type of the response", () => {
  pm.expect(jsonData).to.be.an("object");
  pm.expect(jsonData.name).to.be.a("string");
  pm.expect(jsonData.age).to.be.a("number");
  pm.expect(jsonData.hobbies).to.be.an("array");
  pm.expect(jsonData.website).to.be.undefined;
  pm.expect(jsonData.email).to.be.null;
});
```
### 斷言包含一個對象

檢查對像是否是父對象的一部分：
```
/*
response has the following structure:
{
  "id": "d8893057-3e91-4cdd-a36f-a0af460b6373",
  "created": true,
  "errors": []
}
*/
```
```
pm.test("Object is contained", () => {
  const expectedObject = {
    "created": true,
    "errors": []
  };
  pm.expect(pm.response.json()).to.deep.include(expectedObject);
});

```
Using.deep導致鏈中所有.equal, .include, .members, .keys, 和.property斷言使用深度相等（鬆散相等）而不是嚴格 ( ===) 相等。雖然.eql也比較鬆散，但.deep.equal導致深度相等比較也可用於鏈中的任何其他斷言，而.eql不會。