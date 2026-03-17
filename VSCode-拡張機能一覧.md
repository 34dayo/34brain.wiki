インストール済みのVSCode拡張機能をカテゴリ別にまとめる。

---

## AI / コーディング支援

| 拡張機能 | 説明 |
|----------|------|
| [Claude Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code) | AIがコードを書いたり、バグを直したり、コードの改善案を出してくれるアシスタント。チャットで指示を出すだけでOK。 |
| [GitHub Copilot Chat](https://marketplace.visualstudio.com/items?itemName=github.copilot-chat) | チャット形式でAIに質問できる。「この関数なに？」「こういうコード書いて」といった会話でコーディングを助けてくれる。 |
| [IntelliCode](https://marketplace.visualstudio.com/items?itemName=visualstudioexptteam.vscodeintellicode) | コードを書いているときに、よく使われるパターンを学習してより賢い入力候補を出してくれる。 |
| [IntelliCode API Usage Examples](https://marketplace.visualstudio.com/items?itemName=visualstudioexptteam.intellicode-api-usage-examples) | 「このAPIどうやって使うの？」というときに、GitHubから実際の使用例を探して見せてくれる。 |

---

## Java 開発

| 拡張機能 | 説明 |
|----------|------|
| [Extension Pack for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack) | Java開発に必要な拡張機能をまとめてインストールできるパック。これを入れるだけで基本的なJava環境が整う。 |
| [Language Support for Java](https://marketplace.visualstudio.com/items?itemName=redhat.java) | Javaの入力補完、エラー表示、定義元へのジャンプなど、IDE的な基本機能を提供する中核的な拡張機能。 |
| [Java Language Support](https://marketplace.visualstudio.com/items?itemName=georgewfraser.vscode-javac) | javacベースの軽量なJavaサポート。シンプルなコード解析を行う。 |
| [Debugger for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-debug) | Javaプログラムをデバッグできる。ブレークポイントを置いて一行ずつ実行したり、変数の中身を確認したりできる。 |
| [Test Runner for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-test) | JUnitなどのテストをVSCode上で実行・確認できる。テスト一覧から成功/失敗がひと目でわかる。 |
| [Project Manager for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-dependency) | プロジェクトのパッケージ構成やライブラリの依存関係をツリー表示で確認できる。 |
| [Maven for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-maven) | Mavenプロジェクトを操作できる。`pom.xml`の管理やMavenコマンドの実行がエディタ上でできる。 |
| [Gradle for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-gradle) | Gradleプロジェクトを操作できる。ビルドやタスクの実行をエディタ上でできる。 |
| [Checkstyle for Java](https://marketplace.visualstudio.com/items?itemName=shengchen.vscode-checkstyle) | Javaのコーディングスタイルをチェックする。インデントや命名規則などのルール違反を教えてくれる。 |
| [Java Extension Pack](https://marketplace.visualstudio.com/items?itemName=walkme.java-extension-pack) | Java開発向け拡張機能のセットパック。基本ツールをまとめて導入できる。 |

---

## Spring Boot 開発

| 拡張機能 | 説明 |
|----------|------|
| [Spring Boot Extension Pack](https://marketplace.visualstudio.com/items?itemName=vmware.vscode-boot-dev-pack) | Spring Boot開発に必要な拡張機能をまとめたパック。以下のSpring系ツールを一括で入れられる。 |
| [Spring Boot Tools](https://marketplace.visualstudio.com/items?itemName=vmware.vscode-spring-boot) | `application.properties`の入力補完や、Bean定義へのジャンプなど、Spring Boot固有の開発支援を行う。 |
| [Spring Boot Dashboard](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-spring-boot-dashboard) | Spring Bootアプリの起動・停止・再起動をボタンひとつで操作できるダッシュボード。 |
| [Spring Initializr](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-spring-initializr) | VSCode上からSpring Bootの新規プロジェクトを作成できる。Webブラウザを開かずにプロジェクトのひな形を生成。 |

---

## API / REST 開発

| 拡張機能 | 説明 |
|----------|------|
| [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) | `.http`ファイルにリクエストを書いて、エディタ上から直接APIを叩ける。Postmanのようなツールが不要になる。 |
| [Swagger Viewer](https://marketplace.visualstudio.com/items?itemName=arjun.swagger-viewer) | Swagger(OpenAPI)の定義ファイルを見やすくプレビュー表示する。APIの仕様を視覚的に確認できる。 |

---

## データベース (SQL Server)

| 拡張機能 | 説明 |
|----------|------|
| [SQL Server (mssql)](https://marketplace.visualstudio.com/items?itemName=ms-mssql.mssql) | VSCodeからSQL Serverに接続してクエリを実行できる。SQL文の入力補完や結果の表表示もできる。 |
| [SQL Database Projects](https://marketplace.visualstudio.com/items?itemName=ms-mssql.sql-database-projects-vscode) | データベースのスキーマ(テーブル定義など)をプロジェクトとして管理し、ビルド・デプロイできる。 |
| [SQL Bindings](https://marketplace.visualstudio.com/items?itemName=ms-mssql.sql-bindings-vscode) | Azure FunctionsとSQL Databaseを連携させるための設定を支援する。 |
| [Data Workspace](https://marketplace.visualstudio.com/items?itemName=ms-mssql.data-workspace-vscode) | 複数のデータベースプロジェクトをまとめて管理できるワークスペース機能を提供する。 |

---

## コード品質 / リンター / フォーマッター

| 拡張機能 | 説明 |
|----------|------|
| [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) | JavaScript/TypeScriptのコードを自動チェックし、バグになりそうな書き方やルール違反を警告してくれる。 |
| [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) | コードを保存時に自動で整形してくれるフォーマッター。インデントや改行を統一してくれる。JS, TS, CSS, HTMLなど多数対応。 |
| [SonarLint](https://marketplace.visualstudio.com/items?itemName=sonarsource.sonarlint-vscode) | コードの品質やセキュリティ上の問題をリアルタイムに検出する。「この書き方はバグになりやすい」といった警告を出してくれる。 |

---

## Markdown

| 拡張機能 | 説明 |
|----------|------|
| [markdownlint](https://marketplace.visualstudio.com/items?itemName=davidanson.vscode-markdownlint) | Markdownの書き方をチェックしてくれるリンター。見出しのレベルや空行のルールなどを統一できる。 |
| [Markdown Preview Enhanced](https://marketplace.visualstudio.com/items?itemName=shd101wyy.markdown-preview-enhanced) | Markdownのプレビューを強化する。数式、フローチャート(mermaid)、コード実行結果の埋め込みなどに対応。 |

---

## Git / バージョン管理

| 拡張機能 | 説明 |
|----------|------|
| [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) | Gitの機能を大幅に強化する。「この行を誰がいつ書いたか」の表示、コミット履歴の可視化、ブランチ比較などができる。 |

---

## テスト

| 拡張機能 | 説明 |
|----------|------|
| [Playwright Test for VSCode](https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright) | Playwrightを使ったブラウザの自動テスト(E2Eテスト)をVSCode上で実行・デバッグできる。 |

---

## Angular

| 拡張機能 | 説明 |
|----------|------|
| [Angular Language Service](https://marketplace.visualstudio.com/items?itemName=angular.ng-template) | Angularのテンプレート(HTML)内で入力補完やエラー検出ができるようになる。Angularプロジェクト向け。 |

---

## YAML

| 拡張機能 | 説明 |
|----------|------|
| [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) | YAMLファイルの入力補完やバリデーションを行う。Docker Compose、Kubernetesなどの設定ファイルに便利。 |

---

## クラウド / インフラ

| 拡張機能 | 説明 |
|----------|------|
| [Bicep](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-bicep) | Azureのインフラをコードで定義するBicep言語のサポート。補完やエラー検出ができる。 |

---

## リモート開発 / コラボレーション

| 拡張機能 | 説明 |
|----------|------|
| [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) | Dockerコンテナの中に開発環境を作れる。チーム全員で同じ環境を共有でき、「自分の環境では動くのに」を防げる。 |
| [Live Share](https://marketplace.visualstudio.com/items?itemName=ms-vsliveshare.vsliveshare) | 他の人とリアルタイムで同じコードを編集できる。リモートでのペアプログラミングやコードレビューに便利。 |

---

## その他

| 拡張機能 | 説明 |
|----------|------|
| [Japanese Language Pack](https://marketplace.visualstudio.com/items?itemName=ms-ceintl.vscode-language-pack-ja) | VSCodeのメニューやメッセージを日本語で表示する。日本語化に必要な言語パック。 |
| [.NET Runtime](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.vscode-dotnet-runtime) | 一部の拡張機能が動作するために必要な.NETランタイムを自動でインストール・管理する裏方的な存在。 |
| [TODO Highlight](https://marketplace.visualstudio.com/items?itemName=wayou.vscode-todo-highlight) | コード内の`TODO`や`FIXME`といったコメントを目立つ色でハイライトしてくれる。やり残しを見逃しにくくなる。 |
