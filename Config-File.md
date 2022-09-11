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

## サンプル
```
#comment
# comment
http { #comment
    # Configuration specific to HTTP and affecting all virtual servers  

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
}
```