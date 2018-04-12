ここではWWA Wing PEのメインとなるイメージ表示のプロパティについて説明します。

イメージを表示するまでの過程は [[Macros]] でご確認ください。

# 基本

## pos
```
pos=X,Y(,Origin)
```
表示するX座標とY座標(ピクセル単位)を指定します。Originは表示する位置の始点を指定します。

- 0: 左上
- 1: プレイヤー
- 2: 呼び出し元のパーツの位置

## time
```
time=Time
```
イメージ表示からフレーム時間Timeの分だけ表示します。フレーム時間Timeが過ぎるとイメージは消去されます。

イメージ表示を遅らせたい場合はパーツの「待ち時間」を指定します。

## time_anim
```
time_anim=BeginTime,EndTime
```
イメージを動かすアニメーション処理を行う時間を指定します。**表示開始**からフレーム時間BeginTimeを過ぎるとアニメーション処理が始まり、**アニメーション開始**からEndTimeを過ぎるとアニメーション処理が終わります。

## wait
```
wait=Time(,Parts,X,Y,Type)
```
Timeの時間の分待ちます。timeプロパティと違って待つ間はプレイヤーの操作は効きません。パーツ番号表示位置を指定すると時間経過後にパーツを指定した位置に出現することができます。

Typeに1を指定すると、物体パーツではなく背景パーツを出現します。

## next
```
next=Picture1(,ID1,Picture2,ID2, ...)
```
ピクチャの表示終了後、次のピクチャを表示します。PictureNでピクチャの物体パーツ番号、IDNでIDを指定します。

ID1は省略すると現在表示しているピクチャのIDを使用します。また、+と-で現在表示しているピクチャのIDからの相対指定をすることもできます。

## size
```
size=Width,Height
```
イメージを横幅Width、縦幅Heightをピクセル単位で拡大縮小します。

## clip
```
clip=Width,Height
```
パーツのイメージで指定した場所から横Width、縦Heightをマス単位で領域を指定します。

例えばWWAのイメージ画像で左上3×3マスのフレーム部分の左上をイメージに指定し、かつ `clip=3,3` と指定した場合はフレーム部分全体が表示されるようになります。

## angle
```
angle=Degree
```
イメージをDegreeの角度の分回転します。

## repeat
```
repeat=W,H(,Fill)
```
イメージを横にW、縦にHの分だけ繰り返し表示します。

Fill に 1 を指定すると、イメージを敷き詰めることが出来ます。この場合、WとHの指定は無効になります。

## interval
```
interval=W,H(,ShiftW,ShiftH)
```
repeat で指定したイメージの間隔を指定します。

ShiftW に横幅、 ShiftH に縦幅を指定すると、間隔をずらすことが出来ます。

## opacity
```
opacity=Value
```
透明度です。0.0～1.0で指定できます。0で不透明、1で透明になります。

# アニメーション
アニメーションは `anim_` から始まるプロパティになります。

## anim_straight
```
anim_straight=X,Y
```
1フレーム時間にX座標とY座標をピクセル単位で移動します。

## anim_circle
```
anim_circle=DistanceX,DistanceY,Degree(,Angle)
```
`pos` の位置を中心に、 DistanceX と DistanceY の距離をピクセル単位で空けて、1フレーム時間に Degree の角度の分移動します。

Angleを指定すると、最初の角度を指定することができます。

## anim_zoom
```
anim_zoom=W,H
```
サイズの横幅Wと縦幅Hを1フレーム時間の分だけピクセル単位で上げます。

値はマイナスで指定することができ、この場合は縮小します。

拡大縮小の起点はイメージの中央になります。

## anim_rotate
```
anim_rotate=Degree
```
イメージの角度を1フレーム時間の分だけ上げます。

## anim_fade
```
anim_fade=Value
```
イメージの透明度を1フレームの時間分 Value だけ上げます。

# 加速
アニメーションと対応する形で加速も利用できます。

```
accel_straight=X,Y
accel_circle=Distance,Degree
accel_zoom=W,H
accel_rotate=Degree
accel_fade=Value
```

指定した値は、1フレーム時間の分だけ速さを上げます。

# テキスト
テキストの描画で使うフォントはブラウザのフォント設定に依存するため、使用する環境によって文字の表示が異なる場合があります。

## text
```
text=String(,Align, BaseLine)
```
Stringの文字を描画します。パーツが指定した画像は、背景となって表示します。

普段は指定した座標を左端に描画しますが、Alignを指定すると、以下のように文字の描画位置を替えられます。

- 0: 左(規定)
- 1: 中央
- 2: 右

canvasのプロパティではそれぞれ start, center, end と指定されます。右から左へ描画する文字を利用する場合は逆の方向に文字が描画されます。

BaseLine を指定すると、縦方向にも描画位置を替えられます。

- 0: 上端(規定)
- 1: 中央
- 2: ベースライン
- 3: 下端

## text_var
```
text_var=number
```
[WWA Wing XE](https://github.com/hirarira/WWAWing)が利用できる場合にだけ使えるプロパティです。

変数の番号 number から変数を表示します。

## font
```
font=Size(,Weight,Style,Family)
```
フォントの大きさ(Size)や太さ(Weight)、斜体(Style)、フォントの種類(Family)を指定します。

- Size はピクセル単位で指定します。
- Weight は 0 で通常、 1 で太字になります。
- Style は 0 で通常、 1 で斜体(イタリック体)になります。
- Family はフォント名を指定します。指定したフォントの種類が見つからない場合は既定のフォントが設定されいます。

## color
```
color=R,G,B
```
テキストの色を指定します。RGBそれぞれの値を0～255で指定します。