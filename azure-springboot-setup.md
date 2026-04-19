# Azure Spring Boot アプリ環境構築手順書

## 目的

Azure App Service 上に Spring Boot アプリケーションをデプロイし、Azure SQL Database への接続および Application Insights によるモニタリングを有効化した環境を構築する。

## 対象読者・前提知識

- Azureポータルの基本操作ができること
- Spring Boot / Gradle プロジェクトの構成を理解していること
- Azure CLI を使用する場合はインストール済みであること

## 前提条件

- Azureサブスクリプションが有効であること
- 対象サブスクリプションに対して **Contributor** ロール以上の権限を持つアカウントがあること
- Spring Boot プロジェクト（Gradle、JAR形式でビルド可能なこと）
- Java 21 / Gradle 8.x 以上がローカルにインストールされていること
- （CLI使用時）Azure CLI 最新版がインストールされていること

## パラメータ一覧

| パラメータ | 説明 | 例 |
|---|---|---|
| `<resource-group>` | Azureリソースグループ名 | `myapp-rg` |
| `<location>` | デプロイ先リージョン | `japaneast` |
| `<sql-server>` | SQLサーバー名（グローバル一意） | `myapp-sqlsrv` |
| `<sql-admin-user>` | SQLサーバー管理者ユーザー名 | `sqladmin` |
| `<sql-admin-password>` | SQLサーバー管理者パスワード | ※ポリシー準拠の値を設定 |
| `<sql-db>` | データベース名 | `myapp-db` |
| `<appservice-name>` | App Service アプリ名（グローバル一意） | `myapp-web` |
| `<appservice-plan>` | App Service プラン名 | `myapp-plan` |
| `<appinsights-name>` | Application Insights リソース名 | `myapp-insights` |

---

## 1. リソースグループの作成

### 1-A. リソースグループの作成（Azure CLI）

1. Azureにログインする。

   ```bash
   az login
   ```

2. 使用するサブスクリプションを設定する。

   ```bash
   az account set --subscription "<サブスクリプションID>"
   ```

3. リソースグループを作成する。

   ```bash
   az group create \
     --name <resource-group> \
     --location <location>
   ```

#### 確認

- [ ] `az group show --name <resource-group>` で `"provisioningState": "Succeeded"` が返ること

---

### 1-B. リソースグループの作成（Azureポータル）

1. [Azureポータル](https://portal.azure.com) にサインインする。
2. 上部検索バーで「リソースグループ」を検索し、**[リソースグループ]** を選択する。
3. **[＋ 作成]** をクリックする。
4. 以下を入力して **[確認および作成]** → **[作成]** をクリックする。

   | 項目 | 値 |
   |---|---|
   | サブスクリプション | 対象のサブスクリプションを選択 |
   | リソースグループ | `<resource-group>` |
   | リージョン | `<location>`（例: Japan East） |

#### 確認

- [ ] リソースグループ一覧に `<resource-group>` が表示されること

---

## 2. Azure SQL Database の作成

### 2-A. Azure SQL Database の作成（Azure CLI）

1. SQLサーバーを作成する。

   ```bash
   az sql server create \
     --name <sql-server> \
     --resource-group <resource-group> \
     --location <location> \
     --admin-user <sql-admin-user> \
     --admin-password <sql-admin-password>
   ```

2. Azureサービスからの接続を許可するファイアウォールルールを追加する。

   ```bash
   az sql server firewall-rule create \
     --resource-group <resource-group> \
     --server <sql-server> \
     --name AllowAzureServices \
     --start-ip-address 0.0.0.0 \
     --end-ip-address 0.0.0.0
   ```

3. データベースを作成する。

   ```bash
   az sql db create \
     --resource-group <resource-group> \
     --server <sql-server> \
     --name <sql-db> \
     --edition GeneralPurpose \
     --compute-model Serverless \
     --family Gen5 \
     --capacity 2
   ```

4. JDBC接続文字列を確認・控えておく。

   ```bash
   az sql db show-connection-string \
     --server <sql-server> \
     --name <sql-db> \
     --client jdbc
   ```

#### 確認

- [ ] `az sql db show --server <sql-server> --name <sql-db> --resource-group <resource-group>` でステータスが `Online` であること

---

### 2-B. Azure SQL Database の作成（Azureポータル）

1. Azureポータル上部の検索バーで「SQL データベース」を検索し、**[SQL データベース]** を選択する。
2. **[＋ 作成]** をクリックする。
3. **[基本]** タブで以下を入力する。

   | 項目 | 値 |
   |---|---|
   | サブスクリプション | 対象のサブスクリプション |
   | リソースグループ | `<resource-group>` |
   | データベース名 | `<sql-db>` |
   | サーバー | **[新規作成]** を選択 |

4. **[新しいサーバーの作成]** ダイアログで以下を入力し **[OK]** をクリックする。

   | 項目 | 値 |
   |---|---|
   | サーバー名 | `<sql-server>` |
   | サーバー管理者ログイン | `<sql-admin-user>` |
   | パスワード | `<sql-admin-password>` |
   | 場所 | `<location>` |

5. **[コンピューティング＋ストレージ]** で **[データベースの構成]** をクリックし、**[サーバーレス]** を選択して **[適用]** をクリックする。
6. **[ネットワーク]** タブで **[Azureサービスおよびリソースにこのサーバーへのアクセスを許可する]** を **[はい]** に設定する。
7. **[確認および作成]** → **[作成]** をクリックする。
8. デプロイ完了後、SQLデータベースの **[接続文字列]** → **[JDBC]** からJDBC接続文字列を控えておく。

#### 確認

- [ ] SQLデータベースの概要ページでステータスが **オンライン** であること

> ⚠️ **注意:** ファイアウォールルール `AllowAzureServices` はAzure内のすべてのサービスからの接続を許可します。本番環境では必要なIPのみに絞ることを推奨します。

---

## 3. App Service の作成

### 3-A. App Service の作成（Azure CLI）

1. App Service プランを作成する（Linux）。

   ```bash
   az appservice plan create \
     --name <appservice-plan> \
     --resource-group <resource-group> \
     --location <location> \
     --is-linux \
     --sku P1v2
   ```

2. App Service（Webアプリ）を作成する。

   ```bash
   az webapp create \
     --name <appservice-name> \
     --resource-group <resource-group> \
     --plan <appservice-plan> \
     --runtime "JAVA:21:Java SE:21"
   ```

3. SQL Databaseの接続情報をアプリ設定として登録する。

   ```bash
   az webapp config appsettings set \
     --name <appservice-name> \
     --resource-group <resource-group> \
     --settings \
       SPRING_DATASOURCE_URL="jdbc:sqlserver://<sql-server>.database.windows.net:1433;databaseName=<sql-db>;encrypt=true;" \
       SPRING_DATASOURCE_USERNAME="<sql-admin-user>" \
       SPRING_DATASOURCE_PASSWORD="<sql-admin-password>"
   ```

#### 確認

- [ ] `az webapp show --name <appservice-name> --resource-group <resource-group>` でステータスが `Running` であること

---

### 3-B. App Service の作成（Azureポータル）

1. Azureポータルで **[リソースの作成]** → **[Webアプリ]** を選択する。
2. **[基本]** タブで以下を入力する。

   | 項目 | 値 |
   |---|---|
   | リソースグループ | `<resource-group>` |
   | 名前 | `<appservice-name>` |
   | 公開 | コード |
   | ランタイムスタック | Java 21 |
   | Java Webサーバースタック | Java SE (Embedded Web Server) |
   | オペレーティングシステム | Linux |
   | リージョン | `<location>` |
   | App Service プラン | **[新規作成]** → `<appservice-plan>`（SKU: P1v2） |

3. **[確認および作成]** → **[作成]** をクリックする。
4. デプロイ完了後、App Service の左メニューから **[構成]** → **[アプリケーション設定]** を開く。
5. **[＋ 新しいアプリケーション設定]** をクリックし、以下の3つを登録して **[保存]** をクリックする。

   | 名前 | 値 |
   |---|---|
   | `SPRING_DATASOURCE_URL` | `jdbc:sqlserver://<sql-server>.database.windows.net:1433;databaseName=<sql-db>;encrypt=true;` |
   | `SPRING_DATASOURCE_USERNAME` | `<sql-admin-user>` |
   | `SPRING_DATASOURCE_PASSWORD` | `<sql-admin-password>` |

#### 確認

- [ ] App Service の **[概要]** ページでステータスが **実行中** であること
- [ ] **[構成]** → **[アプリケーション設定]** にDB関連の3項目が表示されること

> 💡 **ヒント:** パスワードなどの機密情報は Azure Key Vault とマネージドIDを組み合わせて管理することを推奨します。

---

## 4. Spring Boot アプリのデプロイ

Spring Boot の `application.properties` に以下を設定しておく（App Serviceの環境変数を参照）。

```properties
spring.datasource.url=${SPRING_DATASOURCE_URL}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}
spring.datasource.driver-class-name=com.microsoft.sqlserver.jdbc.SQLServerDriver
```

### 4-A. Spring Boot アプリのデプロイ（Azure CLI / Gradle plugin）

1. `build.gradle` に Azure Web App Gradle プラグインを追加する。

   ```groovy
   plugins {
     id 'org.springframework.boot' version '<Spring Bootバージョン>'
     id 'com.microsoft.azure.azurewebapp' version '1.10.0'
   }

   azurewebapp {
     subscription = '<サブスクリプションID>'
     resourceGroup = '<resource-group>'
     appName = '<appservice-name>'
     pricingTier = 'P1v2'
     region = '<location>'
     runtime {
       os = 'linux'
       webContainer = 'Java SE'
       javaVersion = 'Java 21'
     }
   }
   ```

2. アプリをビルドする。

   ```bash
   ./gradlew build
   ```

   `build/libs/<アプリ名>.jar` が生成されることを確認する。

3. Azureにデプロイする。

   ```bash
   ./gradlew azureWebAppDeploy
   ```

   以下のメッセージが表示されれば成功。

   ```
   Successfully deployed the artifact to https://<appservice-name>.azurewebsites.net
   ```

#### 確認

- [ ] `https://<appservice-name>.azurewebsites.net` にアクセスしてアプリが応答すること
- [ ] ログストリームでエラーが出ていないこと

   ```bash
   az webapp log tail \
     --name <appservice-name> \
     --resource-group <resource-group>
   ```

---

### 4-B. Spring Boot アプリのデプロイ（Azureポータル）

1. アプリをビルドして JAR ファイルを生成する。

   ```bash
   ./gradlew build
   ```

   `build/libs/<アプリ名>.jar` が生成されることを確認する。

2. Azureポータルで `<appservice-name>` を開く。
3. 左メニューから **[高度なツール]** → **[移動]** をクリックして Kudu コンソールを開く。
4. 上部メニューの **[Tools]** → **[Zip Push Deploy]** を選択する。
5. `build/libs/<アプリ名>.jar` を画面にドラッグ＆ドロップする。
6. デプロイ完了後、App Service の **[概要]** ページの **[既定のドメイン]** リンクをクリックする。

#### 確認

- [ ] ブラウザでアプリが表示されること
- [ ] **[ログストリーム]** でエラーが出ていないこと

---

## 5. Application Insights の設定

### 5-A. Application Insights の設定（Azure CLI）

1. Application Insights リソースを作成する。

   ```bash
   az monitor app-insights component create \
     --app <appinsights-name> \
     --resource-group <resource-group> \
     --location <location> \
     --kind web
   ```

2. 接続文字列（Connection String）を取得する。

   ```bash
   az monitor app-insights component show \
     --app <appinsights-name> \
     --resource-group <resource-group> \
     --query connectionString \
     --output tsv
   ```

3. 接続文字列を App Service のアプリ設定に登録する。

   ```bash
   az webapp config appsettings set \
     --name <appservice-name> \
     --resource-group <resource-group> \
     --settings \
       APPLICATIONINSIGHTS_CONNECTION_STRING="<手順2で取得した接続文字列>"
   ```

#### 確認

- [ ] アプリ設定に `APPLICATIONINSIGHTS_CONNECTION_STRING` が登録されていること

---

### 5-B. Application Insights の設定（Azureポータル）

1. Azureポータルで `<appservice-name>` を開く。
2. 左メニューから **[Application Insights]** を選択する。
3. **[Application Insights を有効にする]** をクリックする。
4. 以下を設定して **[適用]** をクリックする。

   | 項目 | 値 |
   |---|---|
   | Application Insights リソース | **[新しいリソースを作成]** → `<appinsights-name>` |
   | 場所 | `<location>` |

5. 「アプリを再起動しますか？」のダイアログで **[はい]** をクリックする。

   > 💡 **ヒント:** ポータルから有効化するとJVMエージェントが自動で設定され、コードの変更は不要です。

#### 確認

- [ ] Application Insights リソースの **[ライブ メトリック]** にリクエストが表示されること
- [ ] **[アプリケーション マップ]** で App Service と SQL Database の依存関係が表示されること

> ⚠️ **注意:** Application Insights はデータ量に応じた従量課金です。本番環境ではサンプリングレートの設定を検討してください。

---

## トラブルシューティング

| 症状 | 確認箇所 |
|---|---|
| デプロイ後にアプリが起動しない | App Service のログストリームで例外スタックトレースを確認する |
| DB接続エラー（タイムアウト） | SQLサーバーのファイアウォールルールと接続文字列を確認する |
| DB接続エラー（認証失敗） | アプリ設定の `SPRING_DATASOURCE_USERNAME` / `SPRING_DATASOURCE_PASSWORD` を確認する |
| Application Insights にデータが来ない | アプリ設定の `APPLICATIONINSIGHTS_CONNECTION_STRING` が設定されているか確認する |
| Gradle デプロイで認証エラー | `az login` で再ログインし、`az account show` でサブスクリプションを確認する |
