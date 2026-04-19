# Azure 環境構築手順書
## Spring Boot + App Service + Application Insights + Azure SQL Database

| 項目 | 値 |
|---|---|
| サブスクリプション | `sb-01` |
| リソースグループ | `res-01` |
| 作成日 | 2026-04-18 |

---

## 目次

1. [前提条件](#1-前提条件)
2. [リソース名の決定](#2-リソース名の決定)
3. [Azure CLI セットアップ](#3-azure-cli-セットアップ)
4. [リソースグループの確認](#4-リソースグループの確認)
5. [Azure SQL Server / Database の作成](#5-azure-sql-server--database-の作成)
6. [App Service Plan の作成](#6-app-service-plan-の作成)
7. [App Service の作成](#7-app-service-の作成)
8. [Application Insights の作成](#8-application-insights-の作成)
9. [App Service の環境変数設定](#9-app-service-の環境変数設定)
10. [Spring Boot アプリの設定](#10-spring-boot-アプリの設定)
11. [アプリのデプロイ](#11-アプリのデプロイ)
12. [動作確認](#12-動作確認)
13. [運用設定](#13-運用設定)

---

## 1. 前提条件

以下のツールがローカルにインストールされていること。

| ツール | バージョン目安 | 確認コマンド |
|---|---|---|
| Azure CLI | 2.60 以上 | `az version` |
| Java | 21 | `java -version` |
| Gradle | 8.x 以上 | `gradle -version` |

---

## 2. リソース名の決定

本手順書では以下のリソース名を使用する。  
プロジェクトに合わせて変更すること。

| リソース | 名前（例） | 備考 |
|---|---|---|
| リソースグループ | `res-01` | 既存を使用 |
| SQL 論理サーバー | `sql-myapp-prod` | グローバル一意 |
| SQL データベース | `db-myapp-prod` | |
| App Service Plan | `plan-myapp-prod` | |
| App Service (Web App) | `app-myapp-prod` | グローバル一意 |
| Application Insights | `appi-myapp-prod` | |
| Log Analytics Workspace | `log-myapp-prod` | Application Insights の基盤 |
| リージョン | `japaneast` | 要件に合わせて変更 |

---

## 3. Azure CLI セットアップ

```bash
# Azure にログイン
az login

# 使用するサブスクリプションを設定
az account set --subscription "sb-01"

# 設定確認
az account show
```

---

## 4. リソースグループの確認

```bash
# res-01 が存在するか確認
az group show --name res-01

# 存在しない場合は作成
az group create \
  --name res-01 \
  --location japaneast
```

---

## 5. Azure SQL Server / Database の作成

### 5-1. SQL 論理サーバーの作成

```bash
# 管理者パスワードは別途安全な方法で管理すること
SQL_ADMIN_USER="sqladmin"
SQL_ADMIN_PASSWORD="<強力なパスワード>"  # 8文字以上、英大小文字・数字・記号を含む

az sql server create \
  --name sql-myapp-prod \
  --resource-group res-01 \
  --location japaneast \
  --admin-user $SQL_ADMIN_USER \
  --admin-password $SQL_ADMIN_PASSWORD
```

### 5-2. SQL データベースの作成

```bash
az sql db create \
  --resource-group res-01 \
  --server sql-myapp-prod \
  --name db-myapp-prod \
  --edition GeneralPurpose \
  --compute-model Serverless \
  --family Gen5 \
  --capacity 2 \
  --zone-redundant false
```

> **備考**: 本番環境では `--edition` や `--capacity` を要件に合わせて調整すること。  
> 高可用性が必要な場合は `--zone-redundant true` を指定。

### 5-3. ファイアウォール規則の設定

App Service からのアクセスを許可する。

```bash
# Azure 内サービスからのアクセスを許可
az sql server firewall-rule create \
  --resource-group res-01 \
  --server sql-myapp-prod \
  --name AllowAzureServices \
  --start-ip-address 0.0.0.0 \
  --end-ip-address 0.0.0.0
```

> **備考**: `0.0.0.0 - 0.0.0.0` は Azure 内サービスからのアクセスを許可する特殊ルール。  
> 開発時に手元 PC からアクセスする場合は、自分の IP アドレスで追加のルールを作成すること。

### 5-4. 接続文字列の確認

```bash
az sql db show-connection-string \
  --server sql-myapp-prod \
  --name db-myapp-prod \
  --client jdbc
```

出力例（後で使用する）:
```
jdbc:sqlserver://sql-myapp-prod.database.windows.net:1433;database=db-myapp-prod;...
```

---

## 6. App Service Plan の作成

```bash
az appservice plan create \
  --name plan-myapp-prod \
  --resource-group res-01 \
  --location japaneast \
  --is-linux \
  --sku P1V3
```

> **SKU の目安**:
> - 開発・検証: `B2` または `P1V3`
> - 本番: `P2V3` 以上（オートスケールを使う場合）

---

## 7. App Service の作成

```bash
az webapp create \
  --name app-myapp-prod \
  --resource-group res-01 \
  --plan plan-myapp-prod \
  --runtime "JAVA:21:Java SE"
```

> Spring Boot の実行可能 JAR をデプロイするため、Web コンテナは `Java SE`（組み込み Tomcat）を使用する。

---

## 8. Application Insights の作成

### 8-1. Log Analytics Workspace の作成

Application Insights (v2 / workspace-based) には Log Analytics Workspace が必要。

```bash
az monitor log-analytics workspace create \
  --resource-group res-01 \
  --workspace-name log-myapp-prod \
  --location japaneast
```

### 8-2. Application Insights の作成

```bash
az monitor app-insights component create \
  --app appi-myapp-prod \
  --resource-group res-01 \
  --location japaneast \
  --kind web \
  --application-type web \
  --workspace log-myapp-prod
```

### 8-3. 接続文字列の取得

```bash
az monitor app-insights component show \
  --app appi-myapp-prod \
  --resource-group res-01 \
  --query connectionString \
  --output tsv
```

出力例（後で使用する）:
```
InstrumentationKey=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx;IngestionEndpoint=https://japaneast-1.in.applicationinsights.azure.com/;...
```

---

## 9. App Service の環境変数設定

DB 接続情報と Application Insights の接続文字列をアプリケーション設定として登録する。  
ソースコードに秘密情報を含めないようにするため、すべて環境変数で渡す。

```bash
az webapp config appsettings set \
  --name app-myapp-prod \
  --resource-group res-01 \
  --settings \
    SPRING_DATASOURCE_URL="jdbc:sqlserver://sql-myapp-prod.database.windows.net:1433;database=db-myapp-prod;encrypt=true;trustServerCertificate=false;loginTimeout=30;" \
    SPRING_DATASOURCE_USERNAME="sqladmin" \
    SPRING_DATASOURCE_PASSWORD="<パスワード>" \
    APPLICATIONINSIGHTS_CONNECTION_STRING="<手順8-3で取得した接続文字列>" \
    APPLICATIONINSIGHTS_ROLE_NAME="app-myapp-prod" \
    JAVA_TOOL_OPTIONS="-javaagent:/home/site/wwwroot/applicationinsights-agent.jar"
```

> **注意**: パスワード等の秘密情報は Azure Key Vault に格納し、Key Vault 参照を使う方がより安全。  
> Key Vault 参照の設定は別途「Key Vault 連携手順」を参照。

### Java バージョン確認

```bash
az webapp config show \
  --name app-myapp-prod \
  --resource-group res-01 \
  --query linuxFxVersion
```

---

## 10. Spring Boot アプリの設定

### 10-1. build.gradle の設定

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.4.0'
    id 'io.spring.dependency-management' version '1.1.7'
    id 'com.microsoft.azure.azurewebapp' version '1.10.0'  // Azure Gradle Plugin
}

group = 'com.example'
version = '0.0.1-SNAPSHOT'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

// Application Insights agent JAR をダウンロードするための configuration
configurations {
    agent
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'

    // SQL Server JDBC ドライバー
    implementation 'com.microsoft.sqlserver:mssql-jdbc:12.8.1.jre11'

    // Application Insights agent JAR（コードへの変更は不要）
    agent 'com.microsoft.azure:applicationinsights-agent:3.7.8'
}

// Azure Gradle Plugin の設定
azurewebapp {
    subscription = 'sb-01'
    resourceGroup = 'res-01'
    appName = 'app-myapp-prod'
    pricingTier = 'P1V3'
    region = 'japaneast'
    runtime {
        os = 'Linux'
        javaVersion = 'Java 21'
        webContainer = 'Java SE'
    }
    deploy {
        fromGroup = 'bootJar'
        // agent JAR をアプリと同じディレクトリにデプロイ
        files {
            from(configurations.agent) {
                into '.'
                rename { 'applicationinsights-agent.jar' }
            }
        }
    }
}
```

> agent JAR は `/home/site/wwwroot/applicationinsights-agent.jar` に配置される。  
> `JAVA_TOOL_OPTIONS` でこのパスを指定する（手順9参照）。  
> **main クラスの変更は不要。**

### 10-2. application.properties の設定（コード変更不要）

```properties
# データソース（本番は環境変数から取得）
spring.datasource.url=${SPRING_DATASOURCE_URL}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}
spring.datasource.driver-class-name=com.microsoft.sqlserver.jdbc.SQLServerDriver

# JPA
spring.jpa.database-platform=org.hibernate.dialect.SQLServerDialect
spring.jpa.hibernate.ddl-auto=validate

# Application Insights（環境変数から取得）
applicationinsights.connection.string=${APPLICATIONINSIGHTS_CONNECTION_STRING:}
```

---

## 11. アプリのデプロイ

```bash
# ビルド
./gradlew bootJar

# Azure App Service へデプロイ
./gradlew azureWebAppDeploy
```

デプロイ成功時の出力例:
```
BUILD SUCCESSFUL
Successfully deployed the artifact to https://app-myapp-prod.azurewebsites.net
```

---

## 12. 動作確認

### 12-1. アプリへのアクセス

```
https://app-myapp-prod.azurewebsites.net
```

### 12-2. ログの確認

```bash
# ライブログのストリーミング
az webapp log tail \
  --name app-myapp-prod \
  --resource-group res-01
```

### 12-3. Application Insights での確認

Azure Portal > Application Insights `appi-myapp-prod` を開く。

- **ライブ メトリック**: リアルタイムのリクエスト数・応答時間
- **トランザクション検索**: 個別リクエストのトレース
- **障害**: 例外・エラーの一覧
- **パフォーマンス**: レスポンスタイムの分析

### 12-4. DB 接続確認

App Service の Kudu コンソール (`https://app-myapp-prod.scm.azurewebsites.net`) から  
または Application Insights のログで SQL クエリが記録されていることを確認する。

---

## 13. 運用設定

### 13-1. 自動スケール設定（任意）

```bash
# オートスケールプロファイルの作成
az monitor autoscale create \
  --resource-group res-01 \
  --resource app-myapp-prod \
  --resource-type Microsoft.Web/serverfarms \
  --name autoscale-myapp-prod \
  --min-count 1 \
  --max-count 5 \
  --count 1

# CPU 80% 超えたらスケールアウト
az monitor autoscale rule create \
  --resource-group res-01 \
  --autoscale-name autoscale-myapp-prod \
  --condition "CpuPercentage > 80 avg 5m" \
  --scale out 1
```

### 13-2. アラート設定

Azure Portal > Application Insights > アラート から以下を推奨設定として作成する。

| アラート名 | 条件 | 重大度 |
|---|---|---|
| 高エラーレート | 失敗したリクエスト数 > 5 (5分) | Sev2 |
| 高レスポンスタイム | サーバー応答時間 > 3秒 (5分平均) | Sev3 |
| 可用性低下 | 可用性 < 99% | Sev1 |

### 13-3. バックアップ設定（SQL Database）

Azure SQL Database は自動バックアップが有効（最大35日）。  
長期保存が必要な場合は Long-term retention policy を設定する。

```bash
az sql db ltr-policy set \
  --resource-group res-01 \
  --server sql-myapp-prod \
  --database db-myapp-prod \
  --weekly-retention P4W \
  --monthly-retention P12M \
  --yearly-retention P5Y \
  --week-of-year 1
```

### 13-4. デプロイスロット（Blue-Green デプロイ）

```bash
# ステージングスロットの作成
az webapp deployment slot create \
  --name app-myapp-prod \
  --resource-group res-01 \
  --slot staging

# ステージングにデプロイ後、本番とスワップ
az webapp deployment slot swap \
  --name app-myapp-prod \
  --resource-group res-01 \
  --slot staging \
  --target-slot production
```

---

## 参考リンク

- [Azure App Service Java ドキュメント](https://learn.microsoft.com/ja-jp/azure/app-service/quickstart-java)
- [Application Insights for Spring Boot](https://learn.microsoft.com/ja-jp/azure/azure-monitor/app/java-spring-boot)
- [Azure SQL Database 作成](https://learn.microsoft.com/ja-jp/azure/azure-sql/database/single-database-create-quickstart)
- [azure-webapp-gradle-plugin](https://github.com/microsoft/azure-gradle-plugins/wiki/Azure-Web-App)
