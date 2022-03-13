# GitとGit Hub
Gitがローカルでコードを管理できるもので、Git Hubはリモートでコードを管理できるもの。Git Hubのおかげでチーム開発でコードの共有がとても簡単になった。

## Gitの使い方
<img width="950" alt="image" src="https://user-images.githubusercontent.com/82359371/158039633-953e48aa-970f-429e-85b7-df67071b20b2.png">
Git Hubのリポジトリからコードを取得する場所(フォルダ)を作る(どこで取得してもいいけど)

```
mkdir LineBot
cd LineBot
```
それかファイルのところで、右クリックからフォルダ作る
<img width="268" alt="image" src="https://user-images.githubusercontent.com/82359371/158039789-b13434d0-42ad-4d47-929a-13a6a7a5bf84.png">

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
Git Hubのリポジトリが登録されているか確認(のちに出てくるpush先とpull元)
```
git remote -v
```
コードを変更したら以下の流れでコマンドを打っていく

## gitでのコード管理の流れ
変更したファイルの確認(gitが変更したファイルを認識している)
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
commitしてと出てくると思うのでそうする
```
git commit -m "コミットメッセージ"
```

```

```
