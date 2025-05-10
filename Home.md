Welcome to the study_EdgeAI wiki!

# AI の分類
第3次AIブームでは、クラウド上でのAI（実際には Deep Learning）がまず流行した。その後に、IoT と合流してエッジ側でのAIに話題が移っていった。

エッジ側のAIも、2種類に分けられる。
- Linux が動くような MMU があるシステム
- MMU がないワンチップマイコン上で動くシステム

後者を特に TinyML と呼ぶらしい。

# 参考資料
- [TinyMLの技術動向](https://speakerdeck.com/kyotomon/tinymlnoji-shu-dong-xiang)


# エッジ側デバイス
エッジ側デバイスにも選択肢がある。DeepLearning は積和演算の塊なので、浮動小数点の積和演算器の数が重要になる。消費電力や処理速度で差が出てくるはず。
- 汎用マイコン
- NPU付マイコン
- FPGA

# デバイスベンダーの動き

マイコンベンダーでは、

## STMicroElectronics
- [マイコンAIで組込みアプリケーションのパラダイム･シフト](https://youtu.be/Nn4Yz6jNHwU?si=NQs_4xI0WGFaHnNE)
- [STM32マイコン体験実習（組込みAI編） – AI解説](https://youtu.be/P3-JfQdkyDY?si=udW_d8h7PU6bKhkt)

STMicroさんは、「ファンの目詰まりを検出する」というデモを定番として使っているらしい。4年前のものから Youtube に上がっていた。
- [NanoEdge AIデモンストレーション: STM32マイコン上のtinyML予知保全](https://youtu.be/I99yAadawAU?si=YeOlq0G-Bk06OJJi)
- [STM32Cube.AI : STM32マイコン向けにAIモデルを最適化](https://youtu.be/M6lX479_qAU?si=Bt47JQ5oqwkq2As5)
- [組込みAIでモータ予知保全を可能に！](https://youtu.be/FxQ063aBgiY?si=x63Q1vY62EXqE8Va)
- [NanoEdge AIデモンストレーション: X-NUCLEO-IHM07M1ボード上でのフィルタ目詰まりの検出](https://youtu.be/67EPGQu9rdM?si=fhqywXcIMCg8jiky)






### STM32CubeAI
TensorFlow や Keras など Python で書かれたモデルをC/C++に変換してくれるツール。
- [STM32Cube.AI](https://stm32ai.st.com/ja/stm32-cube-ai/)

### STEDGEAI-DC
TensorFlow や Keras など Python で書かれたモデルをC/C++に変換してくれるクラウド上のサービス。
- [ST Edge AI Developer Cloud](https://www.st.com/ja/development-tools/stedgeai-dc.html)

### NanoEdgeAI
AIモデルを作成できるらしい。
- [NanoEdgeAI](https://wiki.st.com/stm32mcu/wiki/Category:NanoEdgeAI)


## Runesas
- [エッジAI？TinyML？Reality AIを通じて学んでみる](https://www.aps-web.jp/academy/mcu-ai/104928/)
- [人工知能（AI）](https://www.renesas.com/ja/key-technologies/artificial-intelligence)
- [Reality AI Tools](https://www.renesas.com/ja/software-tool/reality-ai-tools)

## Microchip Technology
- [Edge AI](https://www.microchip.com/en-us/solutions/technologies/machine-learning)


一方、FPGAでは

# モデル軽量化
- [深層学習モデル軽量化技術まとめ](https://qiita.com/Nurkic/items/a382fc84a34fd0ae9400)

## 枝刈り

## 量子化
- [2. Distillationの基本概念](https://elcamy.com/blog/distillation)
- [Deep Learningにおける知識の蒸留](https://codecrafthouse.jp/p/2018/01/knowledge-distillation/)]

## 蒸留
