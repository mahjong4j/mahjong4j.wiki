## MahjongTile (Enum)
麻雀牌一つ一つの定義をしています
### 数牌
- 萬子はM
- 筒子はP
- 索子はS

が頭に付き、その後に1~9の数字が付きます
例：
- M1 //1萬
- M2 //2萬
- P7 //7筒

### 風牌・三元牌
風牌・三元牌は3文字に短縮して表記しています<br>
[ソース](https://github.com/yu1ro/mahjong4j/blob/master/src/main/java/org/mahjong4j/tile/MahjongTile.java)を参照して下さい

### code/type/number
各パラメータについての説明です

#### Code
全ての牌には連番でCodeを設定しています<br>
このCodeはgetCode()で取得できます
```java
M7.getCode() // 6
S8.getCode() // 25
HAT.getCode() // 32
```
例えば、[MahjongHands(手牌クラス)](https://github.com/yu1ro/mahjong4j/blob/master/src/main/java/org/mahjong4j/hands/MahjongHands.java)などで使っています

#### Type
麻雀牌の種類(萬子や三元牌など)です下記のMahjongTileTypeを保持しています<br>
このTypeはgetType()で取得できます
```java
S4.getType() // SOHZU
P5.getType() // PINZU
SHA.getType() // FONPAI
```
例えば、[HonitsuResolver(混一色判定クラス)](https://github.com/yu1ro/mahjong4j/blob/master/src/main/java/org/mahjong4j/yaku/normals/HonitsuResolver.java)
などで使用しています

#### Number
数牌は1~9の数字　***字牌（風牌・三元牌）は0***を保持しています<br>
このNumberはgetNumber()で取得できます
```java
M4.getNumber() // 4
S9.getNumber() // 9
SHA.getNumber() // 0
CHN.getNumber() // 0
```
例えば、[Shuntsu(順子クラス)](https://github.com/yu1ro/mahjong4j/blob/master/src/main/java/org/mahjong4j/hands/Shuntsu.java)などで使用しています

## MahjongTileType(Enum)
麻雀牌の種類を定義しています

|定義|日本語|
|:-:|:-:|
|MANZU|萬子|
|PINZU|筒子|
|SOHZU|索子|
|FONPAI|風牌|
|SANGEN|三元牌|