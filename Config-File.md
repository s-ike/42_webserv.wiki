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

### 対応外
#### UNIXドメインソケット
`listen unix:パス`  
例：  
`listen unix:/var/run/nginx.sock;`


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