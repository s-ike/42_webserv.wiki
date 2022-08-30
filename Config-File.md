# 仕様
## ファイル形式
拡張子 `.conf` のファイルのみ扱う。

## コメント
- `#`から始まる行
- `（スペース）#`から始まる行
- `{#`から始まる部分文字列
- `{（スペース）#`から始まる部分文字列
- `}#`から始まる部分文字列
- `}（スペース）#`から始まる部分文字列
- `;#`から始まる部分文字列
- `;（スペース）#`から始まる部分文字列

## サンプル
```
#comment
# comment
http {#comment
    # Configuration specific to HTTP and affecting all virtual servers  

    server {
        listen 80; # comment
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
}
```