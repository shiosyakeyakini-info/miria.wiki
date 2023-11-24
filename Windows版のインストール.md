# Windows版の配布について
Windows版Miriaでは[GitHub Release](https://github.com/shiosyakeyakini-info/miria/releases/latest)にて、`miria-installer_<version>_x64.exe`というファイル名でMiriaインストーラーが配布されるようになりました。**Miriaを利用する場合はMiriaインストーラーを利用することをオススメします。**

以下の項ではZip形式で配布されたMiriaのインストール方法について解説します。

## Windows版Miria(Zip)のインストール方法
1, [GitHubのリリース](https://github.com/shiosyakeyakini-info/miria/releases/latest)から`miria_<バージョン>_windows-x64.zip`と書かれたZipファイルをダウンロードする。

2, Zipファイルの中に`Miria`と書かれたフォルダが存在するのでそのフォルダを任意の場所（`C:\Program Files\`以下など）に展開する。

```
C:\
  - Program Files\
    - Miria\ ←展開したフォルダ
      - miria.exe ←展開したフォルダ内に含まれる実行プログラム
```

> このファイルの展開には、Windows標準の展開プログラムだと**約20分かかります**（※）。展開には[7-Zip](https://7-zip.org)を使用することを**強く**推奨します。約2分で展開できます。
> ※Intel Celeron N4000を搭載したタブレットの場合

3, `Miria`フォルダ内にある`miria.exe`をダブルクリックなどで実行すると、Miriaが起動します。

### Miriaのアプリアイコンをメニューに配置したい

1, エクスプローラーで`C:\Users\<ユーザー名>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\`を開く。

2, 開いたフォルダ上で右クリック、表示されたメニューから「新規作成」→「ショートカット」を選択する。

3, 表示されたメニュー（項目の場所）に`miria.exe`の場所を入力（このWikiでは`C:\Program Files\`以下に`Miria`フォルダを配置したので`C:\Program Files\Miria\miria.exe`を入力）して「次へ」を選択する。

4, 表示されたメニュー（ショートカットの名前）に`Miria`などの名前を入力して「完了」を選択する。