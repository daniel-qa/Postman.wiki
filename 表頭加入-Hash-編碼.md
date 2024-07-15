# 表頭加入 Hash 編碼

```
使用 Pre-request Script 脚本实现签名功能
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
var ApiKey = ‘d2e75496895956fa2a6090ee5e9b6b475a712d2aa41d409a9192d0793febd30d’;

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


