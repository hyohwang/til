# Share Git settings across PCs with dotfiles

学んだ日：2026-11-12

## Key points (EN)
- Put shared settings in a private **dotfiles** repository. On a new PC: clone it and run a setup script once.
- Use `includeIf` in the global Git config to switch name and email only under a folder (e.g. `C:/dev/`).
- The repository config (`.git/config`) is **not cloned**, so settings like `core.hooksPath` must be set again on each PC. The setup script does this.
- Never put secrets or sensitive word lists in the repository. Keep them in a separate, protected place.

## 요점 (한국어)
- 여러 PC에서 같은 설정을 쓰려면 비공개 **dotfiles**(설정 파일 모음) 저장소에 넣는다. 새 PC에서는 clone한 뒤 설정 스크립트를 한 번 실행한다
- Git 전역 설정에서 `includeIf`를 쓰면 정해진 폴더 아래에서만 이름과 이메일을 바꿀 수 있다
- 저장소별 설정(`.git/config`)은 clone으로 따라오지 않는다. `core.hooksPath`(훅 = commit 전 등에 실행되는 스크립트가 있는 폴더를 가리키는 설정)도 PC마다 다시 설정한다. 스크립트로 한다
- 키나 숨기고 싶은 단어 목록은 저장소에 넣지 않는다. 별도의 보호된 곳에 둔다

## 要点（日本語）
- 複数の PC で同じ設定を使うには、非公開の **dotfiles**（設定ファイル群）のリポジトリに入れる。新しい PC では clone して、設定のスクリプトを1回実行する
- Git の全体の設定で `includeIf` を使うと、決まったフォルダの下だけ名前とメールを切り替えられる
- リポジトリごとの設定（`.git/config`）は clone では付いてこない。`core.hooksPath`（フック＝commit の前などに動くスクリプトを置くフォルダを指す設定）も、PC ごとに設定し直す。スクリプトで行う
- キーや、伏せたい言葉の一覧はリポジトリに入れない。別の守られた場所に置く

## 手順・コマンド
```powershell
git config --global "includeIf.gitdir/i:C:/dev/.path" C:/dev/dotfiles/gitconfig-personal
# 各リポジトリの中で実行する
git config core.hooksPath .githooks
```

## つまずいた点
- `git remote add origin` で `remote origin already exists` と出た → 送り先の登録が先に済んでいたための、害のないエラー。`git remote -v` で登録先が正しいかを確かめる
