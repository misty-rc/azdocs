# Azure 環境構築手順書（Azure Portal 版）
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
3. [リソースグループの確認](#3-リソースグループの確認)
4. [Azure SQL Server / Database の作成](#4-azure-sql-server--database-の作成)
5. [App Service Plan の作成](#5-app-service-plan-の作成)
6. [App Service の作成](#6-app-service-の作成)
7. [Application Insights の作成](#7-application-insights-の作成)
8. [App Service の環境変数設定](#8-app-service-の環境変数設定)
9. [Spring Boot アプリの設定](#9-spring-boot-アプリの設定)
10. [アプリのデプロイ](#10-アプリのデプロイ)
11. [動作確認](#11-動作確認)
12. [運用設定](#12-運用設定)

---

## 1. 前提条件

以下の条件を満たしていること。

| 項目 | 内容 |
|---|---|
| Azure アカウント | サブスクリプション `sb-01` に **共同作成者** 以上のロール |
| ブラウザ | Microsoft Edge または Chrome 推奨 |
| Java | 21（ローカルビルド用） |
| Gradle | 8.x 以上（ローカルビルド用） |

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
| リージョン | `Japan East` | 要件に合わせて変更 |

---

## 3. リソースグループの確認

1. [Azure Portal](https://portal.azure.com) を開いてサインインする
2. 上部検索バーに「リソース グループ」と入力して選択
3. 一覧から `res-01` を確認する

**`res-01` が存在しない場合は以下の手順で作成する:**

1. **[+ 作成]** をクリック
2. 以下を入力して **[確認および作成]** → **[作成]** をクリック

| 項目 | 値 |
|---|---|
| サブスクリプション | `sb-01` |
| リソース グループ名 | `res-01` |
| リージョン | `Japan East` |

---

## 4. Azure SQL Server / Database の作成

### 4-1. SQL 論理サーバーの作成

1. 上部検索バーに「SQL サーバー」と入力して選択
2. **[+ 作成]** をクリック
3. **[基本]** タブで以下を入力する

| 項目 | 値 |
|---|---|
| サブスクリプション | `sb-01` |
| リソース グループ | `res-01` |
| サーバー名 | `sql-myapp-prod` |
| リージョン | `Japan East` |
| 認証方法 | SQL 認証を使用 |
| サーバー管理者ログイン | `sqladmin` |
| パスワード | ※強力なパスワードを設定（8文字以上、英大小文字・数字・記号含む） |

4. **[確認および作成]** → **[作成]** をクリック

### 4-2. SQL データベースの作成

1. 上部検索バーに「SQL データベース」と入力して選択
2. **[+ 作成]** をクリック
3. **[基本]** タブで以下を入力する

| 項目 | 値 |
|---|---|
| サブスクリプション | `sb-01` |
| リソース グループ | `res-01` |
| データベース名 | `db-myapp-prod` |
| サーバー | `sql-myapp-prod`（手順4-1で作成したもの） |
| ワークロード環境 | 運用 |

4. **[データベースの構成]** をクリックして以下を設定する

| 項目 | 値 |
|---|---|
| サービス レベル | `General Purpose` |
| コンピューティング レベル | `プロビジョニング済み` |
| vCores | 2 |

5. **[ネットワーク]** タブへ進み以下を設定する

| 項目 | 値 |
|---|---|
| 接続方法 | パブリック エンドポイント |
| Azure サービスおよびリソースにこのサーバーへのアクセスを許可する | **はい** |
| 現在のクライアント IP アドレスを追加する | はい（開発 PC からアクセスする場合） |

6. **[確認および作成]** → **[作成]** をクリック

### 4-3. 接続文字列の確認

1. 作成した SQL データベース `db-myapp-prod` を開く
2. 左メニュー **[接続文字列]** をクリック
3. **[JDBC]** タブの接続文字列をコピーして控えておく（手順8で使用）

```
jdbc:sqlserver://sql-myapp-prod.database.windows.net:1433;database=db-myapp-prod;...
```

---

## 5. App Service Plan の作成

1. 上部検索バーに「App Service プラン」と入力して選択
2. **[+ 作成]** をクリック
3. 以下を入力する

| 項目 | 値 |
|---|---|
| サブスクリプション | `sb-01` |
| リソース グループ | `res-01` |
| 名前 | `plan-myapp-prod` |
| オペレーティング システム | Linux |
| リージョン | `Japan East` |
| 価格プラン | `P1V3`（本番は `P2V3` 以上推奨） |

4. **[確認および作成]** → **[作成]** をクリック

---

## 6. App Service の作成

1. 上部検索バーに「App Service」と入力して選択
2. **[+ 作成]** → **[Web アプリ]** をクリック
3. **[基本]** タブで以下を入力する

| 項目 | 値 |
|---|---|
| サブスクリプション | `sb-01` |
| リソース グループ | `res-01` |
| 名前 | `app-myapp-prod` |
| 公開 | コード |
| ランタイム スタック | `Java 21` |
| Java Web サーバー スタック | `Java SE (Embedded Web Server)` |
| オペレーティング システム | Linux |
| リージョン | `Japan East` |
| Linux プラン | `plan-myapp-prod`（手順5で作成したもの） |

4. **[確認および作成]** → **[作成]** をクリック

---

## 7. Application Insights の作成

### 7-1. Log Analytics Workspace の作成

Application Insights (workspace-based) の基盤として必要。

1. 上部検索バーに「Log Analytics ワークスペース」と入力して選択
2. **[+ 作成]** をクリック
3. 以下を入力する

| 項目 | 値 |
|---|---|
| サブスクリプション | `sb-01` |
| リソース グループ | `res-01` |
| 名前 | `log-myapp-prod` |
| リージョン | `Japan East` |

4. **[確認および作成]** → **[作成]** をクリック

### 7-2. Application Insights の作成

1. 上部検索バーに「Application Insights」と入力して選択
2. **[+ 作成]** をクリック
3. 以下を入力する

| 項目 | 値 |
|---|---|
| サブスクリプション | `sb-01` |
| リソース グループ | `res-01` |
| 名前 | `appi-myapp-prod` |
| リージョン | `Japan East` |
| リソース モード | ワークスペース ベース |
| Log Analytics ワークスペース | `log-myapp-prod`（手順7-1で作成したもの） |

4. **[確認および作成]** → **[作成]** をクリック

### 7-3. 接続文字列の確認

1. 作成した Application Insights `appi-myapp-prod` を開く
2. **[概要]** ページの **[接続文字列]** をコピーして控えておく（手順8で使用）

```
InstrumentationKey=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx;IngestionEndpoint=https://japaneast-1.in.applicationinsights.azure.com/;...
```

---

## 8. App Service の環境変数設定

DB 接続情報と Application Insights の接続文字列をアプリケーション設定として登録する。  
ソースコードに秘密情報を含めないようにするため、すべて環境変数で渡す。

1. App Service `app-myapp-prod` を開く
2. 左メニュー **[設定]** → **[環境変数]** をクリック
3. **[アプリ設定]** タブで **[+ 追加]** をクリックし、以下の設定を1件ずつ追加する

| 名前 | 値 |
|---|---|
| `SPRING_DATASOURCE_URL` | `jdbc:sqlserver://sql-myapp-prod.database.windows.net:1433;database=db-myapp-prod;encrypt=true;trustServerCertificate=false;loginTimeout=30;` |
| `SPRING_DATASOURCE_USERNAME` | `sqladmin` |
| `SPRING_DATASOURCE_PASSWORD` | ※手順4-1で設定したパスワード |
| `APPLICATIONINSIGHTS_CONNECTION_STRING` | ※手順7-3でコピーした接続文字列 |
| `APPLICATIONINSIGHTS_ROLE_NAME` | `app-myapp-prod` |
| `JAVA_TOOL_OPTIONS` | `-javaagent:/home/site/wwwroot/applicationinsights-agent.jar` |

4. すべて追加したら **[適用]** をクリック
5. 確認ダイアログで **[確認]** をクリック（App Service が再起動される）

> **注意**: **[適用]** を押さずにページを離れると設定が破棄される。  
> パスワード等の秘密情報は Azure Key Vault に格納し Key Vault 参照を使う方がより安全。

---

## 9. Spring Boot アプリの設定

### 9-1. build.gradle の設定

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
> **main クラスの変更は不要。**

### 9-2. application.properties の設定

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

## 10. アプリのデプロイ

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

## 11. 動作確認

### 11-1. アプリへのアクセス

```
https://app-myapp-prod.azurewebsites.net
```

### 11-2. ログの確認

1. App Service `app-myapp-prod` を開く
2. 左メニュー **[監視]** → **[ログ ストリーム]** をクリック
3. アプリ起動ログ・エラーをリアルタイムで確認する

### 11-3. Application Insights での確認

1. Application Insights `appi-myapp-prod` を開く
2. 以下のメニューで状態を確認する

| メニュー | 確認内容 |
|---|---|
| ライブ メトリック | リアルタイムのリクエスト数・応答時間・エラー率 |
| トランザクション検索 | 個別リクエストのトレース・ログ |
| 障害 | 例外・依存関係エラーの一覧 |
| パフォーマンス | エンドポイントごとの応答時間分析 |

### 11-4. DB 接続確認

Application Insights の **[トランザクション検索]** で SQL 依存関係（`db-myapp-prod`）が記録されていることを確認する。

---

## 12. 運用設定

### 12-1. 自動スケール設定（任意）

1. App Service Plan `plan-myapp-prod` を開く
2. 左メニュー **[スケールアウト (App Service プラン)]** をクリック
3. **[カスタム自動スケール]** を選択して以下を設定する

| 項目 | 値 |
|---|---|
| スケール条件 | メトリックに基づいてスケーリングする |
| 最小インスタンス数 | 1 |
| 最大インスタンス数 | 5 |
| 既定のインスタンス数 | 1 |

4. **[+ ルールの追加]** をクリックしてスケールアウトルールを作成する

| 項目 | 値 |
|---|---|
| メトリック名 | CPU の割合 |
| 演算子 | より大きい |
| しきい値 | 80 |
| 期間 | 5 分 |
| 操作 | カウントを増やす |
| インスタンス数 | 1 |

5. **[保存]** をクリック

### 12-2. アラート設定

1. Application Insights `appi-myapp-prod` を開く
2. 左メニュー **[監視]** → **[アラート]** をクリック
3. **[+ 作成]** → **[アラート ルール]** をクリック
4. 以下の3つを作成する

**① 高エラーレート**

| 項目 | 値 |
|---|---|
| シグナル | 失敗した要求 |
| 演算子 | より大きい |
| しきい値 | 5 |
| 集計期間 | 5 分 |
| 重大度 | 2 - エラー |

**② 高レスポンスタイム**

| 項目 | 値 |
|---|---|
| シグナル | サーバーの応答時間 |
| 演算子 | より大きい |
| しきい値 | 3000 (ms) |
| 集計期間 | 5 分 |
| 重大度 | 3 - 警告 |

**③ 可用性低下**

| 項目 | 値 |
|---|---|
| シグナル | 可用性 |
| 演算子 | より小さい |
| しきい値 | 99 (%) |
| 重大度 | 1 - クリティカル |

### 12-3. バックアップ設定（SQL Database）

Azure SQL Database は自動バックアップが有効（最大35日）。  
長期保存が必要な場合は以下の手順で設定する。

1. SQL データベース `db-myapp-prod` を開く
2. 左メニュー **[データ管理]** → **[バックアップ]** をクリック
3. **[保持ポリシー]** タブを選択
4. `db-myapp-prod` の行をチェックして **[ポリシーの構成]** をクリック
5. 以下を設定して **[適用]** をクリック

| 項目 | 値 |
|---|---|
| 週単位のバックアップ保有期間 | 4 週 |
| 月単位のバックアップ保有期間 | 12 か月 |
| 年単位のバックアップ保有期間 | 5 年 |

### 12-4. デプロイスロット（Blue-Green デプロイ）

1. App Service `app-myapp-prod` を開く
2. 左メニュー **[デプロイ]** → **[デプロイ スロット]** をクリック
3. **[+ スロットの追加]** をクリックして以下を設定する

| 項目 | 値 |
|---|---|
| 名前 | `staging` |
| 設定の複製元 | `app-myapp-prod` |

4. ステージングスロットへデプロイ・確認後、**[スワップ]** をクリックして本番と入れ替える

---

## 参考リンク

- [Azure App Service Java ドキュメント](https://learn.microsoft.com/ja-jp/azure/app-service/quickstart-java)
- [Application Insights for Spring Boot](https://learn.microsoft.com/ja-jp/azure/azure-monitor/app/java-spring-boot)
- [Azure SQL Database 作成](https://learn.microsoft.com/ja-jp/azure/azure-sql/database/single-database-create-quickstart)
- [azure-webapp-gradle-plugin](https://github.com/microsoft/azure-gradle-plugins/wiki/Azure-Web-App)
