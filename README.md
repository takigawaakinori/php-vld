# php-vld

PHP の [VLD (Vulcan Logic Dumper)](https://pecl.php.net/package/vld) を手軽に使うための Docker 環境です。

VLD は PHP のオペコード（中間コード）をダンプできる拡張モジュールです。PHP コードがどのように解釈・実行されるかを確認できます。

## 必要なもの

- Docker
- Docker Compose

## セットアップ

```bash
docker compose up -d --build
```

## 使い方

### オペコードをダンプする

`scripts/` ディレクトリに解析したい PHP ファイルを置き、以下のコマンドを実行します。

```bash
docker compose exec php-vld php -d vld.active=1 -d vld.execute=0 /app/scripts/test.php
```

#### オプションの説明

| オプション | 説明 |
|---|---|
| `vld.active=1` | VLD を有効化する |
| `vld.execute=0` | スクリプトを実行せずオペコードのみダンプする |
| `vld.execute=1` | オペコードをダンプしつつスクリプトも実行する |

### サンプルの実行

リポジトリに含まれるサンプルスクリプト (`scripts/test.php`) でオペコードダンプを試せます。

```bash
docker compose exec php-vld php -d vld.active=1 -d vld.execute=0 /app/scripts/test.php
```

## ファイル構成

```
.
├── Dockerfile          # PHP 8.5 + VLD 環境
├── docker-compose.yml  # コンテナ設定
└── scripts/            # 解析対象の PHP ファイルを置くディレクトリ
    └── sample.php        # サンプルスクリプト
```

## 独自スクリプトを解析する

`scripts/` ディレクトリに PHP ファイルを追加するだけで、コンテナから参照できます。

```bash
# scripts/my_code.php を解析する例
docker compose exec php-vld php -d vld.active=1 -d vld.execute=0 /app/scripts/my_code.php
```
