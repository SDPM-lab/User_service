# user_service

Demo user service in microservice architecture

實驗室微服務架構示範中的使用者（User）服務，負責使用者登入（JWT）與錢包。以 CodeIgniter 4 撰寫，並透過 [`monken/codeigniter4-burner-roadrunner`](https://github.com/monkenWu/CodeIgniter4-Burner-RoadRunner) 在 RoadRunner 上執行。可與 [Anser](https://github.com/SDPM-lab/Anser) 的教學專案（例如 [Anser-Tutorial-Service](https://github.com/SDPM-lab/Anser-Tutorial-Service)）搭配使用。

> **專案狀態**：最後一次提交為 2023-09-27，之後沒有再更新，目前不再維護。

## 技術組成

| 項目 | 內容 |
| --- | --- |
| 框架 | CodeIgniter 4，JWT 使用 `firebase/php-jwt` |
| 伺服器 | RoadRunner（`monken/codeigniter4-burner-roadrunner`） |
| 容器映像 | `webdevops/php:8.1`，服務名稱 `user-service`，主機埠 `8080` 對應容器埠 `8080` |
| 資料庫 | PostgreSQL 11.12（服務名稱 `user_DB`，主機埠 `8340` 對應容器埠 `5432`） |

## 指令

### 初次部署
初次部署環境請記得建立 `anser_project_network` 網路，以利服務間的溝通。

```bash
docker network create anser_project_network
```

### 啟動開發環境

```bash
docker compose up
# 或
docker compose up -d
```

當你執行 `docker compose up` 後，容器會執行 `app/start_service.sh`：若沒有 `vendor` 資料夾就先執行 `composer install`，必要時以 `php spark burner:init RoadRunner` 初始化 RoadRunner，最後以 `php spark burner:start` 打開伺服器。

JWT 簽章金鑰讀取自環境變數 `JWT_SECRET`（CodeIgniter 的 `.env`），資料庫連線也在 `.env` 中設定。

### 關閉開發環境

```bash
docker-compose down
```

### 初始化資料庫

```bash
docker-compose exec user-service php spark migrate
```

會建立 `users`、`wallet` 與 `history` 資料表。

### 執行資料表資料填充

```bash
docker-compose exec user-service php spark db:seed UserSeeder
```

將建立 5 筆使用者資料與對應的錢包。

- 帳號：user1@anser.io ~ user5@anser.io
- 密碼：password

## 可用 API

所有路由定義於 `app/app/Config/Routes.php`。

### `api/v1`

| 方法 | 路徑 | 說明 |
| --- | --- | --- |
| POST | `/api/v1/user/login` | 以 JSON `email`、`password` 登入，成功時回傳 JWT（24 小時有效） |
| GET | `/api/v1/user` | 以 `Authorization` 標頭帶入 JWT，驗證並取得使用者資訊 |
| GET | `/api/v1/wallet` | 取得錢包餘額 |
| POST | `/api/v1/wallet` | 儲值（`addAmount`） |
| POST | `/api/v1/wallet/charge` | 扣款（`o_key`、`total`） |
| POST | `/api/v1/wallet/compensate` | 扣款補償（`o_key`、`addAmount`） |

`wallet` 相關路由需要 `X-User-Key` 標頭指定使用者（`UserFilter`）。

### `api/vDtm`

另有一組全部使用 POST 的路由，供分散式交易實驗使用（`app/app/Controllers/Dtm`，經過 `UserDtmFilter`）：`wallet/show`、`wallet/create`、`wallet/compensate`、`wallet/charge`。

### Postman

請參考根目錄下的 `UserService.postman_collection.json` 檔案，將可使用的 API 匯入 Postman 中。`app/tests/` 內另有 `User_in_Anser.postman_collection.json` 與 `User_in_DTM.postman_collection.json`。

## 專案結構

```
app/                     # CodeIgniter 4 專案根目錄（掛載到容器的 /app）
├── app/
│   ├── Config/Routes.php
│   ├── Controllers/v1/  # api/v1 控制器（UserController、WalletController）
│   ├── Controllers/Dtm/ # api/vDtm 控制器
│   ├── Filters/         # UserFilter、UserDtmFilter
│   └── Database/        # Migrations 與 Seeds
├── tests/               # PHPUnit 測試與 Postman 測試集合
└── start_service.sh     # 容器啟動腳本
docker-compose.yml
UserService.postman_collection.json
```

## 授權

`app/LICENSE` 為 CodeIgniter 4 app starter 附帶的 MIT License。
