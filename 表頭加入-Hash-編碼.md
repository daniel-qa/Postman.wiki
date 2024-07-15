# 表頭加入 Hash 編碼


## 使用 Pre-request Script 脚本实现签名功能

```
var hash = CryptoJS.HmacSHA256("Message", "secret");
//var hashInBase64 = CryptoJS.enc.Base64.stringify(hash);
var authorization = CryptoJS.enc.Hex.stringify(hash);
document.write(hashInBase64);


// 時間 yyyy-MM-dd
var d = new Date();
var y = d.getFullYear();
var m = d.getMonth() + 1 ; // 起始為 0，故加1 
var day = d.getDate();

var M = paddingLeft(m.toString())
var D = paddingLeft(day.toString())

time = y + '-' + M + '-' + D

//document.getElementById("demo").innerHTML = time ;

// ApiKey
var ApiKey = ‘xxx-xxx’;

// hash 編碼
//<script src="https://cdnjs.cloudflare.com/ajax/libs/crypto-js/3.1.9-1/crypto-js.js"></script>
var hash = CryptoJS.HmacSHA256( ApiKey , time);
var authorization = CryptoJS.enc.Base64.stringify(hash);
//document.write(authorization );
//console.log(authorization )

```

//加入header

```
postman.setEnvironmentVariable(‘authorization’, authorization );
```

```
header 設定
Authorization:{{authorization}}
Content-Type:application/json
Accept:application/json; charset=utf-8
```


# sub function 

```
//補0
function paddingLeft(str){
	if(str.length == 2)
	return str;
	else
	return paddingLeft("0" +str,1);
}
```

## Body 設定


點擊 Body tab，選擇 raw 再選擇 JSON，下方區塊則輸入 Web Service 要求的 JSON 格式後點擊 Send 送出請求

直接在 raw 裡面寫 json
```
{
	"lang": "zh-TW",
	"ver": "1.6.0.0000",
	"serial": "3222C6D2-GYUA-7SBG-PQOD-O48F",
	"uuid": "078BFBFF00100FA0-EF584D56-0D1A-BEE2-F681-963180F7CE90",
	"upgrade_code": "",
	"extra_info": ""
}
```

## Header 設定
```
Accept : application/json; charset=utf-8
Content-Type:  application/json
```

