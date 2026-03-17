`_work` は今までのpipelineの実行履歴そのものではなく、pipelineの実行場所

`_work`にはクローンしたソースコードやビルド成果物（artifacts）が蓄積されるため、重くなってディスクを圧迫してしまう。

`_work`の中にも消していいものと消したらいけないものがある。

実行履歴は、DevOpsに管理されている。

azuredevOpsはSaaS。pipelineはymlに従って自動で実行する仕組み。

pipeline実行の流れ
1. ユーザーがDevOpsでpipeline実行・またはトリガー発火
2. DevOpsがジョブをキューに入れる
3. self hosted agent はVMから、devOpsの状態をポーリング（監視）
4. agentがジョブを取得
5. `_work`配下にリポジトリをクローンし、処理を開始する。
6. YAMLの指示に従って、ビルド・テスト・デプロイを実行する
7. 結果をDevOpsに報告する

- Self-hosted agentの**ソフトウェアはMicrosoftが提供**するが、**実行環境（VM）は自分たちで管理**する
- `svc.sh`はagentをsystemdサービスとして管理する（起動・停止・状態確認）。
（svc.sh はエージェントの状態をつかさどる。）

https://chatgpt.com/share/698eebbf-2514-8008-a0b3-a44dcb1a6029