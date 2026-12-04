# Git and GitHub basics

学んだ日：2026-11-04

## Key points (EN)
- Repository: the unit that holds the history (one folder)
- commit: record a change locally, with a message. push: send it to GitHub. pull: bring changes in from GitHub
- branch: try something on a separate line without changing the main line. Pull Request: the place to review a branch's changes before they go into the main line
- `.gitignore`: files not to track (keys, passwords, local-only files)

## 요점 (한국어)
- 저장소(리포지토리): 기록을 남기는 단위(폴더 하나)
- commit: 변경 사항을 설명과 함께 로컬에 기록한다. push: GitHub로 보낸다. pull: GitHub에서 가져온다
- branch: 본선을 바꾸지 않고 다른 갈래에서 시도한다. Pull Request: branch의 변경을 본선에 넣기 전에 확인하는 곳
- `.gitignore`: 기록하지 않을 파일(키, 비밀번호, 로컬에만 두는 것)

## 要点（日本語）
- リポジトリ：記録を残す単位（フォルダ1つ分）
- commit：変更を説明つきで手元に記録する。push：GitHub に送る。pull：GitHub から取り込む
- branch：本線を変えずに別の線で試す。Pull Request：branch の変更を本線に入れる前に確認する場所
- `.gitignore`：記録させないファイル（キー・パスワード・手元だけのもの）

## 手順・コマンド
```bash
git status                  # 何が変わったか
git diff                    # 変えた中身
git add .                   # commit に含める
git commit -m "何をしたか"   # 手元に記録
git push                    # GitHub に送る
git switch -c 試したいこと   # branch を作って移る
git log --oneline           # 記録の一覧
```

## つまずいた点
- commit に使うメールは公開される。個人の記録には GitHub の noreply のメール（`<番号>+<ユーザー名>@users.noreply.github.com`）を使う
- push の前に `git status` と `git diff` で、送る中身を確かめる

## 参考
- GitHub Docs「Setting your commit email address」
