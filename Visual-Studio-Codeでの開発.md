- tutorialフォルダをVisual Studio Codeで開く
  - Windows terminalを開き、以下のコマンドを実行
  - `cd workspace\tutorial`
  - `code .` ←ピリオドを忘れないこと（ピリオドは現在のフォルダの意味。Visual Studio Codeで現在のフォルダを開くというコマンド）
- プログラムの作成
  - VS Code上で「新しいファイル」ボタンを押す
  - 作成されたファイルの名前を`test.py` とする
  - 右下に「Pythonにお勧めの拡張機能をインストールしますか？」と出てくるのでインストールする。（インストール後、Jupyter Notebookを作るかどうかも聞かれるが、今回は使わないので何もせずにタブを閉じる）
  - ファイルに以下のプログラムを記入し、`ctrl + s`で上書き保存
```
for i in range(10):
    print('Hello world!!')
```
- プログラムの実行
  - VS Code上で`ctrl + @` を押すとターミナルが開く
  - ターミナル上で下記のコマンドを実行
  - `python test.py`
  - ターミナルにHello world!!が10回表示されたら成功
