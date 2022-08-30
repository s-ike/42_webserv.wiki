# 仕様
## ファイル形式
拡張子 `.conf` のファイルのみ扱う。

## コメント
- `#`から`\n`までの文字列
- `（スペース）#`から`\n`までの文字列
- `{#`から`\n`までの文字列
- `{（スペース）#`から`\n`までの文字列
- `}#`から`\n`までの文字列
- `}（スペース）#`から`\n`までの文字列
- `;#`から`\n`までの文字列
- `;（スペース）#`から`\n`までの文字列
- `\#comment` バックスラッシュでのエスケープは対応しない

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