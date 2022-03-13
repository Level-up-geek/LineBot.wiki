# GitとGit Hub
Gitがローカルでコードを管理できるもので、Git Hubはリモートでコードを管理できるもの。Git Hubのおかげでチーム開発でコードの共有がとても簡単になった。

## Gitの使い方
Git Hubのリポジトリからコードを取得する場所(フォルダ)を作る(どこで取得してもいいけど)

```
mkdir LineBot
cd LineBot
```
それかファイルのところで、右クリックからフォルダ作る
<img width="268" alt="image" src="https://user-images.githubusercontent.com/82359371/158039789-b13434d0-42ad-4d47-929a-13a6a7a5bf84.png">
<img width="950" alt="image" src="https://user-images.githubusercontent.com/82359371/158039633-953e48aa-970f-429e-85b7-df67071b20b2.png">
使うコードを*Git Hubのリポジトリ*から取得する(上記の画像のところからリポジトリのURLをコピー)
```
git clone リポジトリのURL
```
dirで今いるフォルダの中に何があるか表示して取得したフォルダに移動する
```
dir
cd 取得したフォルダ名
```
※リポジトリはコードを管理する大きい入れ物。全部同じところで違うプロジェクトのコード管理するのは大変だから
Git Hubのリポジトリが登録されているか確認(のちに出てくるpush先とpull元、多分originという名前になっているはず)
```
git remote -v
```
コードを変更したら以下の流れでコマンドを打っていく

## gitでのコード管理の流れ
まず今いる自分のブランチ(ブランチが何かは混乱するのでまだ説明しない)がどこか確認
```
git branch
```
緑色になっているものが今いるブランチ。そこで、mainにいると思うのでブランチを切ってコード管理を始めていく。
つまり、featureブランチを作ってmainブランチからそのfeatureブランチへ移動してからコード管理始める。
```
git branch feature
git checkout feature
```
上記を一つのコマンドにまとめると
```
git checkout -b feature
```
ここから、肝心のgit hubから取得したコードを編集していく。
次に変更したファイルの確認(gitが変更したファイルを認識している)
```
git status
```
gitに変更を反映させる(とりあえずの段階)
```
git add .
```
ここでgitに変更を反映させることができたか確認する
```
git status
```
commitしてと出てくると思うのでそうする(ここでgitに変更を反映させるを確定する)
```
git commit -m "コミットメッセージ"
```
commitできたか確認するには以下のコマンド
```
git log
#commitが多くなったら一つ一つのcommitを一行の情報で確認したい
git log -- oneline
```
gitはあくまで自分のPC内でのコード管理。git hub(みんなにコード共有するため)へgit内でcommitしたコードの情報を送信する。
```
git push [git hubのリポジトリ名] [git hubにcommitしたコードの情報を送信するブランチを指定]
git push origin main
```
ここで、今送信したgit hubのリポジトリ(LineBot)を見に行き[pull request(プルリク)](https://github.com/Level-up-geek/LineBot/wiki/%E3%83%97%E3%83%AB%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88)を出してみる