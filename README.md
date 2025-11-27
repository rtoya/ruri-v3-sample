# ruri-v3-sample

## 起動

```sh
docker compose up
```

## 停止

```sh
docker compose down
```

## 実行

```sh
curl http://localhost:7997/embeddings \
    -H "Content-Type: application/json" \
    -d '{
        "input":"サンプル文章です",
        "model":"cl-nagoya/ruri-v3-310m"
    }' | jq .
```
