# Welcome to the mahjong4j wiki!
ここではざっくり使い方の説明・全体の構成・各クラスの説明などをしていきます

# 使い方
## MahjongHands(手牌)クラス
1. MahjongHandsクラスに手牌を入れて下さい
1. MahjongHandsでは手牌が和了の形かどうかを判定したり、
1. 順子や刻子に振り分けてくれます

## Mahjong(麻雀)クラス
1. 先ほどのMahjongHandsのインスタンスを投げます
1. calculate()を実行します。
1. 役判定をしてくれます
1. getYakumanList()で合致する役満のEnumを返します。
1. getNormalYakuList()で合致する通常役のEnumを返します。

TODO:詳細ページ

# 全体の構成
org.mahjong4j<br>
┃━ hands 手牌に関するパッケージ<br>
┃━ tile 麻雀牌に関するパyakumanッケージ<br>
┃━ yaku 役判定クラスのパッケージ<br>
┃┃━ normals 通常役の判定クラスのパッケージ<br>
┃┃━ yakuman 役満の判定クラスのパッケージ<br>
━ Mahjong.java 役判定のまとめる役目<br>
━ Mahjong4jYakuConfig.java どの役を採用するかを決めます<br>
━ XXXException.java 麻雀のルールと照らしあわせてありえない状況の場合投げられます<br>