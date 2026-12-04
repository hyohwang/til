# CLAUDE.md（til）

共通の決まりは `C:\dev\CLAUDE.md`。ここは til だけの決まり。

- 公開する。社名などを伏せたうえで、だれが読んでも分かる一般的な話として書く
- 1つのファイルに1つの学び。要点・手順やコマンド・つまずいた点・参考
- 分野のフォルダ名は英語・小文字（例：`git`、`python`、`ai`、`english`、`certification`）
- 目次（README）は手で直さない。commit の前に `tools/build_index.py` が作り直す
- 要点は英語（Key points (EN)）、韓国語（요점 (한국어)）、日本語（要点（日本語））の順に3言語で書く。README の説明も同じ順。新しく作る：`python tools/new.py <分野> <題>`
