# CLAUDE.md

@AGENTS.md

プロジェクトの説明・動かし方・コードの構成・気をつけることは AGENTS.md に集約しています。ここには Claude だけに関わることを書きます。

## Claude だけに関わること

- index.html は約1MB あり、Claude アプリの内蔵ブラウザでは file:// で開けない。確認するときは `.claude/launch.json` の piyodora（python の http.server）を使う。localhost:8765 には遊んだセーブが残っていることがあるので、はじめから あそぶ は押さない（試すときはセーブのキーを変えた写しを使う）。
