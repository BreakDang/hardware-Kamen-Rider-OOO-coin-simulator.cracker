# hardware-Kamen-Rider-OOO-coin-simulator
a physicalized hardware circuit cracker which can simulate the Kamen Rider OOO coin's signal

首先让我们了解一下什么是“裆”，这就不得不提China No.1的假面骑士玩具评测者guesss你猜
First, let's get to know what "Dang" is all about—and for that, we have to mention zhangxin, China No.1 Kamen Rider toy reviewer.
まず「裆」とは何かを見ていきましょう。となると、China Number oneのある仮面ライダー玩具レビュアーであるguesss你猜に触れないわけにはいきません。

这家伙于2020年期间多次盗取合租室友的现金，被两位室友怀疑后安装的摄像头拍摄下了完整作案过程并被报警，盗窃视频中他从钱包中挑出了面额较小的钞票放回了面额大的钞票，并走到镜头前把偷来的钞票塞进裤裆里。
This guy stole cash from his roommates multiple times in 2020. After two roommates grew suspicious, a camera they installed captured the entire theft on video, and they called the police. In the footage, he picked the smaller bills out of a wallet, put the larger ones back, then walked up to the camera and stuffed the stolen cash into his pants.
この男は2020年の間に、ルームメイトの現金を何度も盗んだ。二人のルームメイトに疑われた後、設置されたカメラが犯行の一部始終を撮影し、通報された。盗難映像の中で彼は財布から額面の小さい札を選び出し、額面の大きい札を戻し、カメラの前まで歩いて盗んだ札をズボンの中に押し込んだ。

在通过偷室友钱买玩具评测积累了一定人气后，他想到了利用自己高人气通过替玩具厂家打广告来赚取报酬，并在视频观看人数不多时花钱提升播放数据。
‌After building up a following through reviews of toys bought with money stolen from his roommate, he hit on the idea of cashing in on his popularity by taking paid ads for toy manufacturers, and would spend money to inflate view counts when videos weren't getting many viewers.
ルームメイトの金を盗んで買ったおもちゃのレビューで一定の人気を築いた後、彼はその高い人気を利用しておもちゃメーカーの広告を請け負い報酬を得ることを思いつき、動画の視聴者数が少ない時には金を払って再生数を水増ししていた。

在我指出他带货的商品利润率实在高后他依旧我行我素帮助厂家痛宰顾客，所以这个硬币破解器以他偷钱塞进裆部来命名，在中文里“裆”的读音是“dang”，发音与英文的“down”近似。
After I pointed out that the profit margin on the products he was promoting was really high, he still went his own way and helped the manufacturer fleece customers. So this coin simulator is named after him stuffing stolen money into his crotch — in Chinese, "裆" (crotch) is pronounced "dang," which sounds close to the English "down."
彼が販売促進している商品の利益率が実に高いと私が指摘した後も、彼は相変わらず我が道を行き、メーカーとともに客を搾り取るのを手助けしていた。だからこのコインシミュレーターは、彼が盗んだ物を股間に押し込んだことにちなんで名付けられた。中国語で「裆」は「dang」と読み、その発音は英語の「down」に近い。

好了， 让我们回到ooo硬币破解器的问题上来，通过切换8位拨码开关来控制ooo硬币破解器发送全部255个RFID编码，识别距离超过7mm够联动dx刷盘玩了。除此之外因为自己控制芯片里的程序我还可以实现一些特殊玩法，比如一个硬币发射一套联组的三个硬币的编码，或者烧录上假面骑士wizard程序联动wizard腰带。
Okay, back to the OOO coin Cracker issue. By toggling an 8-bit DIP switch, I can get the OOO coin Cracker to transmit all 255 RFID codes; with a read range of over 7 mm, that's enough to link it up with the DX scanner and have some fun. On top of that, since I'm the one controlling the program inside the chip, I can also pull off some special tricks — for example, making a single coin emit the codes of all three coins in one combo, or flashing it with the Kamen Rider Wizard program so it links up with the Wizard Driver.
では、OOOメダルクラッカーの件に戻りましょう。8ビットのDIPスイッチを切り替えることで、OOOメダルクラッカーから255個すべてのRFIDコードを送信させることができ、認識距離が7mmを超えれば、DXスキャナーと連動して遊ぶのに十分です。さらに、チップ内のプログラムは自分で制御しているので、特別な遊び方もいくつか実現できます。たとえば、メダル1枚で1つのコンボ（連組）の3枚分のコードを送信したり、仮面ライダーウィザードのプログラムを書き込んでウィザードドライバーと連動させたりできます。

材料清单
1.pic芯片烧录器pickit3.5
2.pic16LF1503封装I/ST、14脚芯片,必须LF系列F的不行，画板时不要用嘉立创官方标准封装，会导致芯片引脚根部连锡不好维修
3.220pf NPO高频电容0603封装，一定要npo，普通电容不行
4.330pf NPO高频电容0603封装，一定要npo，普通电容不行
5.10K电阻0603封装
6.磁导率0.1mm50U电磁波吸波材料
7.BAT54S肖特基二极管SOT-23 封装，内部为双管串联
8.8pin1.27间距拨码开关
Bill of Materials (BOM)‌
1.PIC chip programmer ‌PICkit 3.5‌
‌2.PIC16LF1503‌ in ‌I/ST‌ package, 14-pin; must be the ‌LF series‌ — the F version is not acceptable. When doing PCB layout, do not use the JLC official standard 3.footprint, as it causes solder bridging at the chip pin root that is hard to repair.
4.‌220 pF NPO high-frequency capacitor‌, 0603 package; must be NPO — ordinary capacitors are not acceptable.
‌5.330 pF NPO high-frequency capacitor‌, 0603 package; must be NPO — ordinary capacitors are not acceptable.
‌6.10 K resistor‌, 0603 package.
‌7.Electromagnetic wave absorbing material‌, 0.1 mm thick, permeability 50 U.
‌8.BAT54S Schottky diode‌, SOT-23 package, internally two diodes in series.
‌9.8-pin DIP switch‌, 1.27 mm pitch.
部品リスト（BOM）‌
1.PICチップ書き込み器 ‌PICkit 3.5‌
‌2.PIC16LF1503‌、‌I/ST‌パッケージ、14ピン。‌LFシリーズ必須‌で、F品は不可。基板設計時は嘉立創（JLC）公式の標準フットプリントを使用しないこと。チップのピン根部で半田ブリッジが発生し、修理が困難になる。
‌3.220 pF NPO高周波コンデンサ‌、0603パッケージ。‌NPO必須‌、一般品は不可。
4.‌330 pF NPO高周波コンデンサ‌、0603パッケージ。‌NPO必須‌、一般品は不可。
‌5.10 KΩ抵抗‌、0603パッケージ。
‌6.電磁波吸収材‌、厚さ0.1 mm、透磁率50 U。
‌7.BAT54Sショットキーダイオード‌、SOT-23パッケージ、内部は2素子直列。
‌8.8ピンDIPスイッチ‌、1.27 mmピッチ。

可以自己去官网下载MPLABX-v5.50-windows-installer.exe与xc8-v4.00-full-install-windows-x64-installer.exe。注意不听劝的可以尝试安装MPLABX的最新版本---包您找不到对应烧录器型号完全无法使用
You can download MPLABX-v5.50-windows-installer.exe and xc8-v4.00-full-install-windows-x64-installer.exe from the official website yourself. Note: if you insist on ignoring this advice and try installing the latest version of MPLABX — guaranteed you won't find the matching programmer model and it simply won't work at all.
MPLABX-v5.50-windows-installer.exe と xc8-v4.00-full-install-windows-x64-installer.exe は、ご自身で公式サイトからダウンロードできます。注意：忠告を聞かずに MPLABX の最新版をインストールしようとすると、対応するライタの型番が見つからず、まったく使えなくなります。

主程序hex文件已经给出，大家可以直接加载烧录。
The main program HEX file is provided — ready for direct loading and flashing.
メインプログラムのHEXファイルは提供済みです。そのままロードして書き込みできます。

烧录程序后请擦拭引脚上的污渍并确保每个拨码卡关都能单独准确识别到它对应的编码
After flashing the program, please wipe off any dirt on the pins and make sure each DIP switch can individually and accurately recognize its corresponding code.
プログラムを書き込んだ後、ピン上の汚れを拭き取り、各ディップスイッチがそれぞれ対応するコードを単独で正確に認識できることを確認してください。

那么欢迎下载使用程序
well，welcome to "dangload" the program
それでは、プログラムをダウンロードしてご利用ください。
