1. インストールする
  - コマンドを使ってインストールする方法

```powershell
winget install --id Python.Python.<バージョン> -e
```
<バージョン>に3.12を入力すると、3.12系で最新のものが自動で選ばれてインストールされる

  - 公式サイトにアクセスしてインストールする方法
https://www.python.org/downloads/ にアクセスして任意のバージョンを選ぶ。

2. バージョンを確認する
```
python --version
```

バージョンが出力されればOK.
pipも使えるようになる。