# 概要
Mod作成用の簡易手引メモを記載する。  

# 開発環境
様々な有志の作成したツールを活用して開発していく形になる。  
もうちょいなんとかなんねえのかなと思わなくはないが仕様なので仕方ない。  
各ツールの使い方は後述。  

### Fluffy Mod Manager
いわゆるMod管理ツール。Mod導入をしていたならば基本的には入っている筈のもの。  
詳細は下記。  
https://github.com/yu-ituki/Mod_MHWs/wiki/Mod%E5%B0%8E%E5%85%A5%E6%89%8B%E9%A0%86  

### RE Framework
https://www.nexusmods.com/monsterhunterwilds/mods/93?tab=files  
RE Engine製のゲーム内にModを導入する下地を作ってくれる。  
上記はワイルズ用にセットアップされたものっぽいので、素直にそれを入れておくと良い。  
なおFluffyの「Downloads」からでも直に入れられる。  

### ree-pak-rs
https://github.com/eigeen/ree-pak-rs/releases  
REEngineのパックファイル形式pakを開いたり閉じたり抽出したりできるツール。  
コマンドラインでも操作でき、かつGUIも付いていて非常に使いやすい。  

### MHWS-Editor
https://www.nexusmods.com/monsterhunterwilds/mods/32?tab=description
ree-pak-rsで抽出したあとのワイルズの各種テーブルデータを自由に編集できるツール。  
ちょっと懐かし感じの操作感で若干操作しづらいが、各IDや定数をプルダウンで選択できたりしてとてもすごい。  
概ね上記説明ページに全部分かりやすく書いてあって優しい。  

### モンハン本体
https://store.steampowered.com/app/2246340/Monster_Hunter_Wilds  
みんなも買ってハンマーを振ろう。  

----

# 事前準備
まずは前述の開発環境を全部入れよう。  
Modの導入環境は下記を参考にするといい。  
https://github.com/yu-ituki/Mod_MHWs/wiki/Mod%E5%B0%8E%E5%85%A5%E6%89%8B%E9%A0%86  

----

# pakについて
pakとはREEngineで取り扱われる（多分）独自形式のパックファイルのようだ。  
この中に様々なデータがパッキングされているため、データを編集する場合は pakを開く -> 編集 -> 上書きModとして配置。 という形になる。  
恐らく仕組み的にはpak内にリソースと該当パス群が

記述中...
