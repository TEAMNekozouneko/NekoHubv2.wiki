コマンドなどの使い方です。

## Spigot version

### `/as`
**エイリアス**: `/sudo`

コマンドを指定したプレイヤーへ代理実行します。そのコマンドが実行できるかは実行者に依存します。
#### 引数
`/as <target> <command>`


`target`: 代理させるプレイヤーを指定します。<br>
`command`: 代理実行するコマンド
##### サンプル
```bash
/as kinakomoti019 /kill nekozouneko
# きなこもちがねこぞうねこをキルするコマンド

/as nekozouneko 永遠にサーバーを続けます。
# ねこぞうねこが「永遠にサーバーを続けます。」とチャットする
```
### `/enderchest`
**エイリアス**: `/ender`, `/ec`

自分のエンダーチェストを開きます。
#### 引数
`/enderchest`

つまりなし!
サンプルもいらん!
### `/move`
> BungeeCordにもNekoHubv2が導入されていないと実行できません

サーバー間移動が可能です。
#### 引数
`/move <server> [target]`

`<server>`: 移動先サーバー名 <br>
`[target]`: 移動するユーザー (未指定の場合自身が移動)
##### サンプル
```bash
/move survival
# survivalサーバーに移動

/move pvp nekozouneko
# ねこぞうねこをpvpサーバーに移動させる
```

### `/nekohubv2`
**エイリアス**: `/nhv2`, `/nh`

プラグインの設定の再読み込みとプラグインの状況が取得できます。
#### 引数
`/nekohubv2 (reload|status)`

`reload`: 設定ファイルの再読み込み
`status`: プラグインの状況確認

サンプルいらないよな!
### `/prefix`
> LuckPermsとそのプレフィックスに対応したプラグインがないと有効化されません

プレフィックスを登録できます (プレフィックスの順位は`9`として登録されます)
#### 引数
`/prefix <target> [<prefix>]`

`<target>`: プレフィックスを登録するプレイヤー
`[<prefix>]`: 登録するプレフィックス (ダブルクオーテーションで囲むとスペースが使えます) / @noneでプレフィックスが削除できます。
##### サンプル
```bash
/prefix Taitaitatata547
# Taitaitatataのプレフィックスを取得

/prefix nekozouneko "&7[&6運営&7] &r"
# ねこぞうねこのプレフィックスを「[運営] 」に変更
```