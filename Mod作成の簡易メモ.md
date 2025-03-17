編集中....  
  
# ■概要
Mod作成用の簡易手引メモを記載する。  

# ■開発環境
様々な有志の作成したツールを活用して開発していく形になる。  
Modを開発する場合、とりあえず下記は全部入れておこう。  
数多くてもうちょいなんとかなんねえのかなと思わなくはないが仕様なので仕方ない。  
各ツールの使い方は後述。  

### ▼Fluffy Mod Manager
いわゆるMod管理ツール。Mod導入をしていたならば基本的には入っている筈のもの。  
詳細は下記。  
https://github.com/yu-ituki/Mod_MHWs/wiki/Mod%E5%B0%8E%E5%85%A5%E6%89%8B%E9%A0%86  

### ▼RE Framework
https://www.nexusmods.com/monsterhunterwilds/mods/93?tab=files  
RE Engine製のゲーム内にModを導入する下地を作ってくれる。  
上記はワイルズ用にセットアップされたものっぽいので、素直にそれを入れておくと良い。  
なおFluffyの「Downloads」からでも直に入れられる。  

### ▼ree-pak-rs
https://github.com/eigeen/ree-pak-rs/releases  
REEngineのパックファイル形式pakを開いたり抽出したりできるツール。  
コマンドラインでも操作でき、かつGUIも付いていて非常に使いやすい。  

### ▼RETool 
https://fluffyquack.com/tools/REtool.rar  
Modをpak化したり、既存のModのpakを開いたりできる。  
Modの勉強をするには他のModを開いて見るのが一番楽。  

### ▼MHWS-Editor
https://www.nexusmods.com/monsterhunterwilds/mods/32?tab=description  
ree-pak-rsで抽出したあとのワイルズの各種テーブルデータを自由に編集できるツール。  
ちょっと懐かし感じの操作感で若干操作しづらいが、各IDや定数をプルダウンで選択できたりしてとてもすごい。  
概ね上記説明ページに全部分かりやすく書いてあって優しい。  

### ▼モンハン本体
https://store.steampowered.com/app/2246340/Monster_Hunter_Wilds  
みんなも買ってハンマーを振ろう。  

----

# ■pakファイルについて
pakとはREEngineで取り扱われる（多分）独自形式のパックファイルのようだ。  
この中に様々なデータがパッキングされているため、データを編集する場合は pakを開く -> 編集 -> 上書きModとして配置。 という形になる。  
現状ではハッシュチェック等でガードされているのか、オリジナルのpakを上書きしても動かないらしい。  
RE Frameworkの「loose file loader」機能を使用し、特定パスのリソースを上書きする、という形で解決しているようだ。  

----

# ■データの編集手順
データの編集手順を記載する。  
ここでは「ショップに並んでいるラインナップに捕獲系のアイテムを追加するMod」の作成を例として取り上げる。  

基本的な手順は下記となる。（詳細は後述）  
1. ree-pak-rs でそれっぽいファイルを探してExtract  
2. MHWS-Editor で.user.3ファイル等を編集＆セーブ
3. Modに必要なファイル群を用意して再pak
4. Modの基本情報をpakと同一フォルダに用意し、zip化
5. Fluffy or Voltexにドラッグ
  
### ▼1: ree-pak-rs でそれっぽいファイルを探してExtract
ree-pak-rs を使ってやりたいことに対する該当ファイルを探す。  
こちらで見つけた解析情報は[このページ](https://github.com/yu-ituki/Mod_MHWs/wiki/%E8%A7%A3%E6%9E%90%E6%83%85%E5%A0%B1)に載せている。   
Extract（展開、抽出）には下記手順を踏む。  
1. ree-pak-rs.exe を開く
![image](https://github.com/user-attachments/assets/ad68561f-3f0f-4b4b-8550-7da62980b0bc)

2. ゲーム本体フォルダにあるpakファイルを一個ずつドラッグ
![image](https://github.com/user-attachments/assets/1faea71c-3cbe-4d17-9742-5e460cbd89aa)

3. 「File Name Table」 で「MHWs_STM_Release.list」 を選択
![image](https://github.com/user-attachments/assets/300b7d02-463e-4d6f-ba2f-f2bbf2599977)

4. 「Render Tree」を押す
![image](https://github.com/user-attachments/assets/cf9f74db-68b8-4b9b-9752-11ef632448f0)

5. 目的のデータが無ければ「Close」し、再度別のpakを展開
![image](https://github.com/user-attachments/assets/16fad5ed-d816-431f-a162-13b49619861e)

以降これの繰り返しとなる。めんどくさい＆勘だよりなところがあるのでもう少しいい方法が無いか模索中...    
今回のケースではItemShopData.user.3 というデータが該当の物となる。  
  
### ▼2: MHWS-Editor で.user.3ファイル等を編集＆セーブ
MHWS-Editor を開き、.user.3ファイルをドラッグ＆ドロップする。  
開くと環境によってはwin11でこういう「怖いの開くの駄目よウィンドウ」が出てくることが、無視して良い。  
「詳細情報」を押すと実行できる。  
![image](https://github.com/user-attachments/assets/5a7733b1-30b0-45cc-b1da-fd34379b6623)

![image](https://github.com/user-attachments/assets/b51b2125-3047-4418-9f49-48ff5760a075)

開くとこんな感じの古めかしいウィンドウが開く。  
![image](https://github.com/user-attachments/assets/92205a02-cb7f-40ad-96f8-0c6cd929d8dd)

右上のここで日本語に変えることができる。  
![image](https://github.com/user-attachments/assets/83df3346-c4d1-4460-b410-a4c4773d3c90)
![image](https://github.com/user-attachments/assets/f218a12a-c5bd-4e80-aa4f-597288f19663)
  
今回のケースのショップテーブルでは多分だが、  
index値、商品ラインナップのID値、ストーリーがどこまで進んだら開放されるかフラグ、売れるか、などが設定できるっぽい。  
カラム名でおおよそそんな感じやろなあという予測。  

Ctrl + I で一行追加されるので、各カラムに任意の値を入れていく。  
MHWS_EditorではIDやフラグなどはなんとドロップダウンメニューで選択できるようになっている。すごい。  
![image](https://github.com/user-attachments/assets/06a75bd7-4080-493d-9945-e3afec51b964)

カラム入力後は「OK Enter」を押して決定。  
その後は Ctrl + S か、ウィンドウ上部の「Save(Ctrl+S)」ボタンを押すことで編集が反映できる。  

### ▼3: Modに必要なファイル群を用意して再pak



### ▼4: Modの基本情報をpakと同一フォルダに用意し、zip化
基本的なModのフォルダ構成は下記の形になっている。と思う。  
* modinfo.ini
* Fluffy上のサムネ画像
* Modのpakファイル
![{EB91F421-BA97-4891-8795-E9936440E1CA}](https://github.com/user-attachments/assets/be842382-aab8-445e-94e7-9ba8b9e1c625)

modinfo.ini は下記書式となる。  
```
name=<Modの名前>
version=<Modのバージョン>
description=<Modの説明文>
author=<作者名>
screenshot=<Fluffy上のサムネ画像ファイル名>
NameAsBundle=<複数Mod種類がバンドルされている際の名前（後述）>
```

