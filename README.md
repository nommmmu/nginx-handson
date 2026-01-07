# Nginx ハンズオン環境

Dockerを使ったNginxのハンズオン環境です。ログの確認や設定ファイルの変更を実際に試すことができます。

## 📁 ディレクトリ構成

```
nginx_sample/
├── docker-compose.yml      # Docker Compose設定
├── conf/                    # Nginx設定ファイル
│   ├── nginx.conf          # メイン設定
│   └── default.conf        # サーバー設定
├── html/                    # Webコンテンツ
│   ├── index.html          # トップページ
│   ├── test.html           # テストページ
│   └── 404.html            # カスタム404ページ
└── logs/                    # ログファイル（自動生成）
    ├── access.log          # アクセスログ
    └── error.log           # エラーログ
```

## 🚀 起動方法

### 1. 環境の起動

```bash
# コンテナをバックグラウンドで起動
docker-compose up -d

# ログを表示しながら起動する場合
docker-compose up
```

### 2. 動作確認

ブラウザで以下のURLにアクセスしてください：
- http://localhost:8080

## 📊 ログの確認

### リアルタイムログ監視

別のターミナルを開いて以下のコマンドを実行：

```bash
# アクセスログをリアルタイム表示
tail -f logs/access.log

# エラーログをリアルタイム表示
tail -f logs/error.log

# 両方同時に表示
tail -f logs/*.log
```

### Dockerコンテナのログ

```bash
# コンテナのログを表示
docker-compose logs -f nginx
```

## 🔧 ハンズオン演習

### 演習1: ログの確認

1. ブラウザで http://localhost:8080 にアクセス
2. `logs/access.log` でアクセスが記録されることを確認
3. 存在しないページ（例: http://localhost:8080/notfound）にアクセス
4. `logs/error.log` でエラーが記録されることを確認

```bash
tail -f logs/access.log
```

### 演習2: 設定ファイルの変更

#### カスタムレスポンスヘッダーの追加

`conf/default.conf` のserverブロックに以下を追加：

```nginx
add_header X-Custom-Header "Hello from Nginx!";
```

変更を反映：
```bash
docker-compose restart
```

確認：
```bash
curl -I http://localhost:8080
```

#### リダイレクトの設定

`conf/default.conf` に以下を追加（コメント解除）：

```nginx
location /old-page {
    return 301 /test.html;
}
```

変更を反映後、http://localhost:8080/old-page にアクセスして確認。

### 演習3: ログフォーマットの変更

`conf/nginx.conf` でログフォーマットを変更：

```nginx
# main → detailed に変更
access_log  /var/log/nginx/access.log  detailed;
```

変更を反映：
```bash
docker-compose restart
```

アクセスして、より詳細なログが記録されることを確認。

### 演習4: 静的ファイルの追加

新しいHTMLファイルを作成：

```bash
cat > html/custom.html << 'EOF'
<!DOCTYPE html>
<html>
<head><title>カスタムページ</title></head>
<body><h1>カスタムページです</h1></body>
</html>
EOF
```

http://localhost:8080/custom.html にアクセスして確認（再起動不要）。

## 🛠️ 便利なコマンド

```bash
# 起動
docker-compose up -d

# 停止
docker-compose down

# 再起動（設定変更後）
docker-compose restart

# ログ確認
docker-compose logs -f

# コンテナに入る
docker-compose exec nginx bash

# Nginx設定のテスト
docker-compose exec nginx nginx -t

# Nginxをリロード（再起動せずに設定反映）
docker-compose exec nginx nginx -s reload
```

## 🧪 その他の試せる設定

### アクセス制限

特定のIPからのみアクセス許可：

```nginx
location /admin {
    allow 192.168.1.0/24;
    deny all;
    root /usr/share/nginx/html;
}
```

### Basic認証

```bash
# コンテナ内でパスワードファイル作成
docker-compose exec nginx sh -c "echo -n 'user:' >> /etc/nginx/.htpasswd"
docker-compose exec nginx sh -c "openssl passwd -apr1 >> /etc/nginx/.htpasswd"
```

`conf/default.conf` に追加：
```nginx
location /secure {
    auth_basic "Restricted Area";
    auth_basic_user_file /etc/nginx/.htpasswd;
    root /usr/share/nginx/html;
}
```

### レート制限

`conf/nginx.conf` のhttpブロックに追加：

```nginx
limit_req_zone $binary_remote_addr zone=mylimit:10m rate=10r/s;
```

`conf/default.conf` に追加：
```nginx
location /api {
    limit_req zone=mylimit burst=20;
    # 処理内容
}
```



## 📚 参考情報

- [Nginx公式ドキュメント](https://nginx.org/en/docs/)
- [Nginx設定リファレンス](https://nginx.org/en/docs/dirindex.html)
- ログフォーマット変数: http://nginx.org/en/docs/http/ngx_http_log_module.html

## 💡 Tips

- 設定変更後は必ず `nginx -t` で構文チェックを行う
- 大きな変更の前は設定ファイルをバックアップする
- ログは定期的にローテーションする
- 本番環境では適切なセキュリティ設定を追加する
