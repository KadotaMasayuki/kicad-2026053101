# Arduino nano with DC12-24V Peripheral

3.3V, 5V といった電圧で動作するArduino nanoに、DC12〜24Vのデバイスを接続する。

想定している構成は、

- Arduino nano
- DC12V Power Supply
- x1 DC12V input
- x4 DC12V output(Open Collector)

ユニバーサル基板で配線するのが面倒なので基板化。
オープンコレクタはトランジスタアレイで実現。
入手性を考慮して、基板のフットプリントは入出力8本のDIPで作成。7本や6本のトランジスタアレイを使う場合は、1ピン側を空けるように実装することでそのまま使用できる。


