![RumiCarロゴ](https://www.rumicar.com/wp-content/uploads/2020/08/IMG_0184.png "RumiCarロゴ")
![RumiCar写真](https://www.rumicar.com/wp-content/uploads/2020/05/rumicar_logo.jpg "RumiCar写真")

# RumiCar

> [!IMPORTANT]
> ## 📢 お知らせ / Announcement
>
> **Arduino IDE用のRumiCarライブラリは、Arduino公式のLibrary Managerに登録されました。**
>
> インストール手順（Arduino IDE 内で完結します）:
>
> 1. Arduino IDEのメニューから「スケッチ」→「ライブラリをインクルード」→「ライブラリを管理...」を開く
> 2. 検索ボックスに `RumiCar` と入力
> 3. 表示された `RumiCar` を選び「インストール」をクリック
> 4. 依存ライブラリ（VL53L0X）のインストール確認が表示されたら「Install all」を選択
>
> ライブラリのソースコード（参考）: [RumiCar-group/RumiCar-lib](https://github.com/RumiCar-group/RumiCar-lib)
>
> このリポジトリ内にあった `ArduinoAndESP32/Libraries/` 配下の旧ライブラリ（`.zip` と `RumiCar/` フォルダ）は**削除しました**。古い資料に残る「RumiCar.zip を選択」という手順はもう使えません。上記の Library Manager をご利用ください。
>
> ---
>
> **The RumiCar Arduino library has been published to the Arduino Library Manager.**
>
> Installation steps (all done inside Arduino IDE):
>
> 1. Open **Sketch → Include Library → Manage Libraries...** in Arduino IDE
> 2. Type `RumiCar` in the search box
> 3. Click **Install** on the `RumiCar` entry
> 4. When prompted to install the dependency (VL53L0X), choose **Install all**
>
> Library source code (for reference): [RumiCar-group/RumiCar-lib](https://github.com/RumiCar-group/RumiCar-lib)
>
> The local copy that used to be under `ArduinoAndESP32/Libraries/` **has been removed**. Older materials may still say "select RumiCar.zip" — that procedure no longer works; please use the Library Manager above.

**日本語** | [English (README.en.md)](README.en.md)

コンピュータモジュールの種類によりプログラムや使用コンピュータ言語が異なります。
Arduino Nano と ESP32 の場合はフォルダArduinoAndESP32をお使いください。
Raspberry Pi Zero W の場合はフォルダRasPiをお使いください。Raspiはコンピュータ言語はPythonです。
Raspberry Pi Zero 2 W ＋ カメラの場合は別リポジトリ [RumiCar-Zero2Cam](https://github.com/RumiCar-group/RumiCar-Zero2Cam) をお使いください（ビルド不要で、SD カードイメージを書き込むだけで動きます。案内は [Zero2Cam](Zero2Cam/README.md) フォルダ）。

画像はYouTubeへのリンクです。クリックしてご覧ください。

- [RumiCar紹介動画](https://youtu.be/DxaY2eCzJzo)
- [衝突回避](https://youtu.be/95pc_4Wf14U)
- [Part 2 of 2 RumiCar on test course](https://youtu.be/oHujTh9AwAw)
- [車載カメラ視点](https://youtu.be/16kOgLMo-Tg)

[![RumiCar紹介動画](http://img.youtube.com/vi/DxaY2eCzJzo/0.jpg)](https://www.youtube.com/watch?v=DxaY2eCzJzo "RumiCar紹介動画")
[![RumiCar衝突回避動画](http://img.youtube.com/vi/95pc_4Wf14U/0.jpg)](https://youtu.be/95pc_4Wf14U "RumiCar衝突回避動画")
[![RumiCarテスト走行動画](http://img.youtube.com/vi/oHujTh9AwAw/0.jpg)](https://www.youtube.com/watch?v=oHujTh9AwAw "RumiCarテスト走行動画")
[![RumiCar車載カメラ視点動画](http://img.youtube.com/vi/16kOgLMo-Tg/0.jpg)](https://www.youtube.com/watch?v=16kOgLMo-Tg "RumiCar車載カメラ視点動画")
### 関連リポジトリ（RumiCar ファミリー）

<!-- AUTO-REPOS-JA:START -->
<!-- この表は自動生成です。手で編集しないでください(毎日、公開リポジトリ一覧から再生成されます)。
     説明文・表示順の変更は .github リポジトリの profile/repos-meta.json を編集してください。
     This table is auto-generated daily from the org's public repositories.
     Edit profile/repos-meta.json in the .github repository to change descriptions/order. -->
| リポジトリ | 内容 | ★ |
|---|---|---|
| [**RumiCar**](https://github.com/RumiCar-group/RumiCar) | 本体。サンプルプログラム、ハンズオン教材(PDF)、結線図、開発資料、シミュレータ用プログラム/コース | 35 |
| [**RumiCar-Simulator**](https://github.com/RumiCar-group/RumiCar-Simulator) | ブラウザで動く自動運転シミュレータ(インストール不要・実機互換) | - |
| [**RumiCar-PhotoStrip**](https://github.com/RumiCar-group/RumiCar-PhotoStrip) | 通信量にやさしい写真ストリップ(どのサイトでも使える汎用Web部品・MIT) | - |
| [**RumiCar-VideoLoop**](https://github.com/RumiCar-group/RumiCar-VideoLoop) | 動画ダイジェスト小窓(無音ティーザーをランダム連続再生・クリックで本編へ・MIT) | - |
| [**RumiCarRos**](https://github.com/RumiCar-group/RumiCarRos) | ROS 2対応の実装 | 3 |
| [**RumiCar-Zero2Cam**](https://github.com/RumiCar-group/RumiCar-Zero2Cam) | Raspberry Pi Zero 2 W＋カメラ版。車載プログラム(C++)、PCの走行管理アプリ(C#)、SDカードイメージ(Releasesから入手) | 1 |
| [**RumiCar-lib**](https://github.com/RumiCar-group/RumiCar-lib) | Arduinoライブラリのソースコード(導入はArduino IDEのライブラリマネージャから。ここからのダウンロードは不要) | - |
| [**RumiCar-eLearning**](https://github.com/RumiCar-group/RumiCar-eLearning) | RumiCar e-Learning へのコメント・改良案の受付窓口。Issues からどうぞ。 / Comments and ideas for the RumiCar e-Learning lessons - please open an issue. | - |
| [**RumiCar-AutoPost-Guide**](https://github.com/RumiCar-group/RumiCar-AutoPost-Guide) | Publish a WordPress post; What's New and the Facebook Page update automatically. A bilingual methods guide (ja/en) — setup, pitfalls, and log-based verification. | - |
| [**RumiCar-ReleaseNotes-Guide**](https://github.com/RumiCar-group/RumiCar-ReleaseNotes-Guide) | Publish a GitHub Release, get paired JA/EN WordPress articles automatically — a methods guide with the reference implementation from rumicar.com | - |
| [**RumiCarEX**](https://github.com/RumiCar-group/RumiCarEX) | 関連プロジェクトのfork(派生車体) | - |
| [**micro-airc**](https://github.com/RumiCar-group/micro-airc) | 関連プロジェクトのfork(AI RCカー) | 1 |
| [**rumicar-duck**](https://github.com/RumiCar-group/rumicar-duck) | 関連プロジェクトのfork(アヒル型走行車) | - |
<!-- AUTO-REPOS-JA:END -->

### フォルダの説明

- [**ArduinoAndESP32**](https://github.com/RumiCar-group/RumiCar/tree/master/ArduinoAndESP32)フォルダ<br>RumiCarのコンピュータモジュール(CM)のArduino Nano版とESP32版用のサンプルプルプグラムです。<br>ハンズオンで使用するプログラム（Exercise、Exercise-1.1〜4.2）は、RumiCarライブラリ（v0.6.0以降。Exercise-4 はv0.5.0から、Exercise-2.5・3.3 とハンドルの強さ（`RC_steer` の第2引数）はv0.6.0から）のスケッチ例に入っています。Arduino IDEの「ファイル」→「スケッチ例」→「RumiCar」から開いてください。このフォルダには上級編（Exercise-A2.3など）とサンプルプログラムがあります。RumiCarハンズオン用の資料は[**ハンズオン用テキスト**](https://github.com/RumiCar-group/RumiCar/tree/master/Hands-on%20text)フォルダの下に保存されていますのでまずそちらを参照ください。

  - **Exercise-1 距離を測ってみよう！**<br>RumiCarには車体の前方に3個のレーザー測距モジュールを搭載しています。レーザー測距モジュールは人体に無害のレーザー光線を対象物に当て、その反射光が戻ってくるまでの***時間***を計測することによって距離を測定します。音速はマッハと呼ばれ時速1000km以上の速度ですが、光の速さはその音速の***88万倍***も速いです。その光が反射して返ってくるまでのとても短い時間を計って距離を計測するなんて凄いですね。
  
    - **Exercise-1.1 中央のセンサで測距しよう！**<br>RumiCarに3個搭載されているレーザー測距モジュールのうちの一つ、中央のセンサーを使って距離を測ってみます。Arduino IDEが持っているシリアルモニタの機能を使い、測定した距離を皆さんのパソコンにリアルタイムで表示します。センサの前に手をかざして手を前後に動かすと、手とセンサの間の距離が変わりますのでシリアルモニタに表示される距離の値もリアルタイムで変化します。
    - **Exercise-1.2 3つのセンサで測距だ！**<br>RumiCarに搭載されている3個のセンサを全部同時に動かしてみましょう。左、中央、右のそれぞれのセンサが測定した距離の値を同時にリアルタイムでパソコンの画面に表示します。
    - **Exercise-1.3 シリアルプロッタを使ってみよう**<br>Arduino IDEにはシリアルプロッタの機能もあります。これはデータを自動でグラフ表示してくれる機能です。プログラムはExercise-1.2と同じものを使いますが測定した距離値がリアルタイムに色分けされてグラフ化表示されます。Exercise-1.2と同じようにセンサの前に手をかざしてグラフが変化するか見てみましょう。どの色のグラフがどのセンサの値を表示しているか確かめましょう。このExerciseではExercise-1.2のプログラムをそのまま使いますので専用のプログラムはありません。
  - **Exercise-2 モータ制御**<br>RumiCarはハンドルを曲げる時と走行する時にモータを使います。RumiCarではCMのコンピュータがプログラムに従って、ハンドルを動かしたりRumiCarが走るためにタイヤを回転させたりします。コンピュータモジュールを使ってRumiCarのモータを動かしてみましょう。
    - **Exercise-2.1 ハンドルを切る**<br>RumiCarの前のタイヤを左右に動かしてみましょう。このプログラムではハンドルを左右に切ってそのまま0.5秒保持します。その動作を繰り返します。つまり、左に切って0.5秒、右に切って0.5秒、また左に切って0.5秒と、ずっと繰り返します。
    - **Exercise-2.2 速度制御**<br>RumiCarの走る速度をコントロールしてみましょう。コンピュータモジュールからの命令によって走行用車輪、すなわち後ろのタイヤを回転させます。タイヤの回転速度を変化させることによりRumiCarの走るスピードを変化させることができます。ここではプログラムを使ってタイヤの回転速度を段階的に変化させます。モータの回転音が変わりますのでタイヤの回転を見るのと同時にモータの音の変化にも気をつけてみてください。
    - **Exercise-2.3 前進と後進**<br>実際の自動車は前に進んだり後ろに下がったりします。RumiCarも同様に前進や後進ができます。プログラムを使ってRumiCarを前進させたり後進させてみましょう。RumiCarを走らせる場所が無い時は、RumiCarを手にしっかり持って後ろのタイヤが前進方向に回転したり、後進方向に回転するのを確認しましょう。
    - **Exercise-2.4 ジグザグ走行**<br>RumiCarをジグザグに走行させてみましょう。ハンドルを左右に切りながら前進します。RumiCarを走らせられる場所が無い場合はRumiCarをしっかり手に持って期待通りの動きになっていることを確認しましょう。
    - **Exercise-2.5 ハンドルの強さを変えてみよう**<br>`RC_steer` には2つ目の値でハンドルの強さ（0〜255）を付けられます。強さ255（いちばん強い）と128（半分）で左右に切り、タイヤの動きの違いを見てみましょう。ハンドルはサーボではなくDCモーターなので、同じ強さでもどれだけ曲がるかは車体や電池で変わります。強さは「3割増し」「半分」のような目安として使います。
  - **Exercise-3 自律走行基礎**<br>自律走行の基礎としてセンサ等が取得した情報を元に判断してRumiCarを制御してみます。前方の障害物や左右の壁などの距離を測定し、停止したり左右にハンドルを切りながらRumiCarを走行させてみます。
    - **Exercise-3.1 安全に停止する車**<br>前方に障害物を発見して安全に停止する車を考えます。RumiCarが直進中に前方に障害物を発見したら停止し、障害物が無くなったら走行そ再開します。障害物が近づいてきたら、安全のために後進します。あなたの手を障害物と仮定してRumiCarがあなたの手にぶつからずに停止するか試してみましょう。RumiCarが停止中にあなたの手をRumiCarに近づけたら安全確保のためにRumiCarが後進しますか？
    - **Exercise-3.2 市街地を走る車**<br>このExerciseでは実際に走行コースを設置してRumiCarを走らせます。左右の壁や前方の障害物を検知しながらRumiCarが走行します。
    - **Exercise-3.3 なめらかに走る車**<br>Exercise-3.2の車は左右どちらかに必ずハンドルを切るので蛇行します。左右の差が小さければまっすぐ走り、差が大きければ広い側へ切るようにして、ハンドルの強さを走りながら調整します（効かなければ1.3倍、行き過ぎたら半分）。シリアルモニタに表示される強さ（Power）の変化も見てみましょう。
  - **Exercise-4 AIと一緒にプログラムを改良しよう**<br>やりたいことを日本語で伝えて、AIコーディングエージェント（教材ではGoogleのAntigravity CLI）にスケッチを書き換えてもらいます。方針を考えるのは人、書くのはAI、確かめるのは人。スケッチ例のフォルダにはAIへの指示を書いた`AGENTS.md`が同梱されていて、「名前を付けて保存」すると一緒にコピーされます。解答例（`Exercise-4.1-Answer`、`Exercise-4.2-Answer`）もスケッチ例にあります。
    - **Exercise-4.1 スリップしない前進と後進**<br>Exercise-2.3の発展問題です。「加減速をもう少しスムースにして」のように頼み、AIが書き換えた差分を読んで承認し、実機で確かめます。
    - **Exercise-4.2 はまったら切り返す車**<br>Exercise-3.2の車はカーブで壁に斜めに当たると前後に小刻みに動くだけで抜け出せません。「はまったことをどう知るか」（前後切替の回数、距離が変わらない、三方が近い）と「ハンドルを切り返して脱出する手順」を自分で考えてからAIに頼みます。
- **[ESP32](https://github.com/RumiCar-group/RumiCar/tree/master/ESP32)フォルダ**<br>RumiCarのCMのうち、ESP32はWiFiやBluetoothなどの通信機能を内蔵しています。ここではESP32のBluetooth機能を使ってRumiCarのセンサ測距値を無線で取得して表示させたり、RumiCarをワイヤレスで制御するサンプルプログラムが入っています。
     - **BLEフォルダ**<BR>Bluetooth Low Energy(BLE)での通信。RumiCarのESP32版CMに搭載されているBLEを使ってスマホ(iPhone)と通信してみましょう。3個の測距モジュールでの距離計測値をiPhoneのBLE Scannerとのアプリで表示させています。マルチコネクトが可能なので、個別の機器と接続や切断が不要ですので、一度に複数の機器から1台のRumiCarに接続することができます。展示会などで来場者に各自のスマホからRumiCarに接続してもらい、自分のスマホで計測値を表示させて楽しんでいただくことなどが可能です。
    - **Bluetoothフォルダ**<br>Exercise-1.2はRumiCar ESP32版CM用Bluetoothシリアル通信のサンプルプログラムです。RumiCarをWindows PCとBluetoothで接続してRumiCarのレーザー測距モジュールの測定距離値をパソコンに表示したり、パソコンからコマンドを送ってRumiCarを操作することができます。
      - Windos10とペアリング
      - 設定->デバイス->Bluetoothとその他のデバイス->Bluetoothまたはその他のデバイスを追加する->Bluetooth
      - RumiCar_ESP32を選択
      - デバイスマネージャー->ポート(COMとLPT)で"Bluetooth リンク経由の標準シリアル(COM #)"　を確認する。 #は数字です。　(2個表示される)
      - Arduino IDEの設定でツール->シリアルポート　で、上記COM #に合わせる
      - ESP32が「ケーブルを繋いでいない」のに測距値がシリアルモニタに表示できます。
      - PC側からコマンドを送ってRumiCarをコントロールできます。
      - サンプルプログラムはコマンド「r」、「l」、「f」、「b」に対応しています。それぞれ右、左、前進、後進を0.5秒実行します。コマンドは全て小文字です。 Arduino IDEのシリアルモニタの送信でコマンドを送ります。
      - ケーブル接続が不要なので、走行中に実際の測距データをPC側で取得したり、PC側からコマンドを送ってラジコンのような操作をすることができるようになります。

- **[RasPi](https://github.com/RumiCar-group/RumiCar/tree/master/RasPi)フォルダ**<br>RumiCarのコンピュータモジュールのラズパイ版のライブラリ（RumiCar.py）とサンプルプログラムです。Pythonで記述されています。関数名・値の意味・戻り値はArduino版のライブラリ（RumiCar-lib v0.7.0。ハンドルの強さと、RC_readの上限を決めるRC_setReadLimitを含む）と同じで、Exercise-1.1〜3.3の構成もArduino版と揃えています。プログラムはArduinoと同じく`setup()`と`loop()`で書き、`python3 ../RumiCar.py Exercise-1.1.py`のように動かします。ラズパイ版CMを使ってRumiCarを動かす場合にお使いください。
  - **Exercise-1 距離を測ってみよう！**
    - **Exercise-1.1 中央のセンサで測距しよう！**
    - **Exercise-1.2 3つのセンサで測距だ！**   
  - **Exercise-2 モータ制御**   
    - **Exercise-2.1 ハンドルを切る**    
    - **Exercise-2.2 速度制御**
    - **Exercise-2.3 前進と後進**
    - **Exercise-2.4 ジグザグ走行**  
    - **Exercise-2.5 ハンドルの強さを変えてみよう**
   - **Exercise-3 自律走行基礎**
     - **Exercise-3.1 安全に停止する車**   
     - **Exercise-3.2 市街地を走る車**
     - **Exercise-3.3 なめらかに走る車**
- **[Zero2Cam](https://github.com/RumiCar-group/RumiCar/tree/master/Zero2Cam)フォルダ**<br>Raspberry Pi Zero 2 W ＋ Camera Module 2 を搭載した RumiCar の案内です。プログラム本体は別リポジトリ [**RumiCar-Zero2Cam**](https://github.com/RumiCar-group/RumiCar-Zero2Cam)（車載は C++、PC の走行管理アプリは C#）にあり、[Releases](https://github.com/RumiCar-group/RumiCar-Zero2Cam/releases) の SD カードイメージを書き込むだけで動きます（ビルド不要）。PC から状態と車載カメラの画像を見ながら収録し、判断データを改良して車に送れます。配線はラズパイ Zero W 版 CM と同じです。
 - **[ハンズオン用テキスト](https://github.com/RumiCar-group/RumiCar/tree/master/Hands-on%20text)フォルダ**<br><!-- handson-text:begin -->RumiCarのハンズオン用テキスト（テキスト3.4。日本語版と英語版のPDF、各202ページ）が保存されているフォルダです。RumiCarの歴史や仕組み、サンプルプログラムを使ってRumiCarを動作させる方法や例、ハンドルの強さを使うExercise-2.5・3.3、AIと一緒にプログラムを改良するExercise-4（声でAIに頼む /voice の使い方、数値の根拠と決め方を含む）が載っています。ハンズオン用テキストはPDF形式で約14MBほどのファイルサイズです。GitHubから直接参照しようとすると表示できないことがあるようです。一旦ダウンロードしていただいてからご覧ください。<!-- handson-text:end -->
- **[教育機関向け追加課題](https://github.com/RumiCar-group/RumiCar/tree/master/%E6%95%99%E8%82%B2%E6%A9%9F%E9%96%A2%E5%90%91%E3%81%91%E8%BF%BD%E5%8A%A0%E8%AA%B2%E9%A1%8C)フォルダ**<br>RumiCarを教材として教育機関にて授業や演習で利用する場合の追加課題です。Rumicarハンズオンの資料はRumiCarの仕組みや構成を学べるように作られています。学生が自ら更に深く考えて課題を克服し、より良いアルゴリズムを開発できるように研究課題の基礎やグループワークに使えるように追加の課題をまとめました。是非ご利用ください。
- **[開発用資料](https://github.com/RumiCar-group/RumiCar/tree/master/%E9%96%8B%E7%99%BA%E7%94%A8%E8%B3%87%E6%96%99)フォルダ**<br>RumiCarの車体やCMを自作する場合の開発用資料です。

  1. RumiCarを自作する場合はまず「RumiCarの作り方」をご覧いただき、RumiCarを作製後、作製したCMとRumiCarが正しく動作できているかの確認のために、「RumiCarの動作確認方法」の内容に従ってご確認ください。是非多くの人たちにオリジナルのRumiCarを作製いただき、RumiCarの世界を楽しんで頂けると嬉しいです<br>1.1 CMの作製においてArduino Nano以外のCM作製のための情報を追加しました。<br>1.2 ステアリングをサーボ化する場合のピンアサイン(13番ピン)を追加しました。
  1. RumiCarを受け取ったり、運送等により故障していないかを確認する場合は「RumiCarの動作確認方法」の内容に従ってRumiCarが正常動作するかご確認ください。
  1. 各CM別のピンアサイン表があります。プログラムの互換性確保のためCMを自作する場合の結線はそれに従ってください。<br>
  - **結線図フォルダ**
    - 結線図(ArduinoNano).jpg<br>RumiCarの基本である、Arduino Nano版CMの結線図です。RumiCarをこれから始める人向け。
    - 結線図(Raspberry Pi Zero W).png<br>ラズパイZero W版CMの結線図です。Pythonを使いたい方、画像認識、AI等挑戦されたい方向け(上級者向け)。
    - 結線図RumiCarG3.1_ESP32.jpg<br>ESP32版CM結線図です。WiFiやBluetooth接続、ニューラルネットワーク(NN)プログラム等に挑戦されたい方向け(上級者向け)。
    - 車体接続結線表.jpg<br>RumiCar車体側の結線図です。車体を自作されたい方は、このインターフェイスに合わせて作製ください。
    - ピンアサインArduino-ESP32-RasPi-Obniz<br>Rumicar車体のインターフェイスと、各CMのArduino nano、ESP32、ラズパイ、Obnizのピンアサインを一つの表にまとめたものです。
  - **RumiCarの作り方**（テキスト1.7、[日本語版](%E9%96%8B%E7%99%BA%E7%94%A8%E8%B3%87%E6%96%99/RumiCar%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9.pdf)・[英語版 How to Build a RumiCar](%E9%96%8B%E7%99%BA%E7%94%A8%E8%B3%87%E6%96%99/How%20to%20Build%20a%20RumiCar.pdf)）<br>RumiCar車体の開発方法や各種CMの作製方法が掲載されています。RumiCarの自作を考えられている方は、この資料を参考に是非オリジナルのRumiCarを作製してみてください。作製したRumiCarは「RumiCarの動作確認方法.pdf」の内容に従って動作確認ができます。
  - **RumiCarの動作確認方法**<br>RumiCarを新規に作製した場合や、運送などにより故障が発生していないか、のためにRumiCarが正常に動作するか確認するための手順をまとめた資料です。こちらを参考にRumiCarの動作確認をしましょう。

- **RumiCar Simulator(ブラウザ版シミュレータ)**<br>ブラウザ上で RumiCar の走行プログラムを書いて試せるシミュレータです → [**RumiCar Simulator**](https://www.rumicar.com/simulator/)。実機が無くてもプログラムの動作を確認でき、車種(FF/FR/4WD × ノーマル/ドリフト)ごとの挙動の違いも体験できます。ここで作った Arduino C++ のプログラムは**そのまま実機 RumiCar でも動作**します。ソースコードは [**RumiCar-group/RumiCar-Simulator**](https://github.com/RumiCar-group/RumiCar-Simulator) で公開しています(自分のサーバーで動かす手順も同梱)。
  - **[programs](https://github.com/RumiCar-group/RumiCar/tree/master/programs)フォルダ**<br>シミュレータ用の走行プログラム集です。車種別に最適化した「Fable Racing Line」6種と、その**設計思想・各定数の意味・実車でのチューニング手順**を [programs/README.md](https://github.com/RumiCar-group/RumiCar/tree/master/programs) に解説しています(各 .ino の冒頭にも「なぜこの設定にしたか」を記載)。利用者が改変したプログラムは [programs/community](https://github.com/RumiCar-group/RumiCar/tree/master/programs/community) に別名で投稿でき(プルリクエスト方式)、シミュレータの「🌐 みんなの投稿」から誰でも再利用できます。
  - **[courses](https://github.com/RumiCar-group/RumiCar/tree/master/courses)フォルダ**<br>シミュレータ用のコースデータです。30種のテストコースと、利用者が投稿したコース([courses/community](https://github.com/RumiCar-group/RumiCar/tree/master/courses/community))が入っています。投稿方法は [courses/README.md](https://github.com/RumiCar-group/RumiCar/tree/master/courses) を参照してください。

### ハードウェア構成

RumiCar 車体は、車体前部に **3 基のレーザー測距（ToF）モジュール**（左・中央・右）を搭載し、その測定値をコンピュータモジュール（CM）が処理して、ステアリングと走行モータを制御します。CM は USB ケーブルで PC に接続してプログラムを書き込みます。

CM は用途に応じて複数の選択肢があります。

| CM | 言語 | 主な用途 |
|---|---|---|
| **Arduino Nano** | C++ | 基本構成。これから始める方向け |
| **ESP32** | C++ | Wi-Fi / Bluetooth・BLE 連携、ニューラルネットワーク等（上級者向け） |
| **Raspberry Pi Zero W** | Python | 画像認識・AI 等（上級者向け） |
| **Raspberry Pi Zero 2 W ＋ カメラ** | C++（車載）／C#（PC） | カメラ画像を PC に送って収録し、判断データを改良する自動運転。SD カードイメージで配布 → [RumiCar-Zero2Cam](https://github.com/RumiCar-group/RumiCar-Zero2Cam)（配線は Zero W 版と同じ） |
| **Obniz** | — | ピンアサイン表に対応表を掲載 |

結線図・ピンアサイン表・「RumiCar の作り方」「RumiCar の動作確認方法」は、上の「フォルダの説明」にある[開発用資料フォルダ](https://github.com/RumiCar-group/RumiCar/tree/master/%E9%96%8B%E7%99%BA%E7%94%A8%E8%B3%87%E6%96%99)にあります。自作される場合は、プログラムの互換性確保のため、ピンアサイン表に従って結線してください。

### 参加する（協力者募集）

RumiCar は有志で開発しています。**一緒に RumiCar したい方・企業を募集しています。**

- ソフトウェア（自動運転アルゴリズム、IDE、画像認識、Autoware 導入）
- ハードウェア（車体開発・量産、CM 開発、PCB 設計）
- Website 編集・管理（WordPress）、技術アドバイザー
- 広報（YouTube 動画編集、イベント告知）、イベント運営、資金調達

貢献可能な分野とモチベーションを添えて **info@RumiCar.com** までご連絡ください。各国での開発・教室・トレーニング・カンファレンス開催も計画しており、各国拠点でご協力いただける方を探しています。

  ### その他大事なこと
  - [**RumiCar website**](https://www.rumicar.com)<br>RumiCarのwebisteです。今後このwebisteを発展させたいので、websiteの編集をしてくださる方は是非ご連絡ください!
  - [**RumiCar YouTube**](https://www.youtube.com/channel/UCVg3CBSVBcc_00FdC6q2wDg)<br>RumiCarのYouTubeチャンネルです。RumiCarの紹介動画や各種走行動画、開発途中の各種テストの動画などがアップロードされています。是非チャンネル登録をお願いします。また、動画編集をしてくださる方も是非ご連絡ください。
  - [**RumiCar group**](https://www.facebook.com/groups/rumicar)<br>RumiCarのFaceBookグループです。皆様のご参加をお待ちしてます。
  - [**connpass**](https://rumicar.connpass.com)<br>RumiCarの走行会や開発教室、オンラインセミナーなどイベント告知や参加者募集のページです。RumiCarイベントに参加ご希望の方は是非メンバー登録をお願いいたします。
  - [**RumiCarハンズオン中継の録画**](https://youtu.be/99zH73B8NUo)<br>ALGYANとコラボしたRumiCarイベントのアーカイブです。イベント内でExerciseの解説やデモをしています。

Issue・プルリクエストは**英語でも日本語でも歓迎**します。 / Issues and pull requests are welcome in English or Japanese.
