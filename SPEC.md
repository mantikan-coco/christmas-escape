# ゲーム仕様書（2026-12-12）
## 目的
escape from santa’s secret room。クリスマスの朝、QRコードからスマートフォンのブラウザで遊び、最後に家の中の贈り物の隠し場所を知る。GitHub Pagesで公開。個人情報は記載しない。
## 目標仕様
- 縦画面（素材1080×1920を基準）、4方向の部屋を移動。タイトルに雪の演出。リセット可能。
- 文字クッキー9個 C H R I S T M A S を集める。取得時に拡大表示し、元の場所から消え、インベントリに入る。Sは2個を別IDで管理する。
- 謎の候補・引き継ぎ情報：ぬいぐるみ（猫3、犬3、雪だるま2）、窓の外の4本の木の高さ、ツリーの丸4色の大きさ（赤小、青やや小、黄やや大、緑大）、皿のクッキーの向き。正確な入力順や各謎と報酬の対応は素材と最新の決定を照合して確定する。
- 靴下、引き出し、ドールハウス、クローク、プレゼント箱、本などの開閉差分を利用する。各タップ範囲・文字配置は未確定として扱い、画像に合わせる。
- 最後はドア横のプレートに9文字を並べ CHRISTMAS を完成させる。クリア後に「Somewhere in your home…」と隠し場所のヒント。3通りの結末を用意する。既存config.jsには3種類の仮ヒントがある。最終の文言・分岐方法は確認して確定。
- 鍵などの追加演出より、まず遊べる完成版を優先。
## 素材（ルートで確認したファイル名）
- 背景：view1.webp ～ view4.webp
- 差分：view1_socks_up.webp、view2_door.webp、view2_drawer.webp、view3_cloak.webp、view3_door.webp、view4_book.webp、view4_box.webp
- 拡大候補：view3_door_up.png、view4_cookie_up.webp、view4_window_up.webp、view1_socks_up.webp（差分との用途要確認）
- 文字：c.webp、h.webp、r.webp、i.webp、s.webp、t.webp、m.webp、a.webp、s2.webp
- 旧素材候補：room1～4.webp、box.webp、cookies.webp、door_detail.webp、images/。削除しない。
## 運用
新規チャットではまず SPEC.md と PROGRESS.md を読む。全画像や過去会話を一括取得せず、対象画面の素材とコードだけ確認する。仕様の未確定部分は推測で確定しない。作業ごとにPROGRESS.mdを更新する。
