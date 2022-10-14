# 仕様
## ファイル形式
拡張子 `.conf` のファイルのみ扱う。

## コメント
### 対応
- `#`から`\n`までの文字列
- `（スペース）#`から`\n`までの文字列
- `{#`から`\n`までの文字列
- `{（スペース）#`から`\n`までの文字列
- `}#`から`\n`までの文字列
- `}（スペース）#`から`\n`までの文字列
- `;#`から`\n`までの文字列
- `;（スペース）#`から`\n`までの文字列
### memo
- `\#comment`, `a#comment` 文字列の途中の#はコメントにならない

## listen ディレクティブ
### IPアドレス指定
`listen IPアドレス:ポート番号;`  
例：  
`listen 192.0.2.1:80;`  
ポート番号のデフォルト値は80である
例：  
`listen 192.0.2.1;`
IPアドレスのデフォルト値は全てのインターフェイスアドレスと意味する`*`である  
`listen *:80;` = `listen 80;` = `listen *;`

### NGINXでの検証
動く：  
listen 127.0.0:80;  
listen 127.0:80;  
listen 2130706432:80;（127.0.0.0:80）  
listen 2130706433:80;（localhost:80）  
エラー：
listen 127:80;  
nginx: [emerg] bind() to 0.0.0.127:80 failed (99: Cannot assign requested address)  
listen 256:80;  
nginx: [emerg] bind() to 0.0.1.0:80 failed (99: Cannot assign requested address)  
listen 21307006433:80;  
nginx: [emerg] host not found in "21307006433:80" of the "listen" directive in /etc/nginx/conf.d/default.conf:3  

### 対応外
#### UNIXドメインソケット
`listen unix:パス`  
例：  
`listen unix:/var/run/nginx.sock;`

## error_page ディレクティブ
example:
```
error_page 404             /404.html;
error_page 500 502 503 504 /50x.html;
```
```
error_page 402;
nginx: [emerg] invalid number of arguments in "error_page" directive in /etc/nginx/conf.d/default.conf:5

error_page 402 /error.html 403;
nginx: [emerg] invalid value "/error.html" in /etc/nginx/conf.d/default.conf:5

error_page 0 /error.html;
nginx: [emerg] value "0" must be between 300 and 599 in /etc/nginx/conf.d/default.conf:5

error_page 499 /error.html;
nginx: [emerg] invalid value "499" in /etc/nginx/conf.d/default.conf:5
```

### 設定順
```
error_page 404 error1.html;
error_page 404 error2.html;
error_page 404 error.html;

-> error1.htmlが採用される
```


## サンプル
```
#comment
# comment
server {
    listen #comment
    80;#comment
    # configuration of HTTP virtual server 1       
    location /one {
        # configuration for processing URIs starting with '/one'
    }
    location /two {
        # configuration for processing URIs starting with '/two'
    }
} 
    
server {
    # configuration of HTTP virtual server 2
}
```