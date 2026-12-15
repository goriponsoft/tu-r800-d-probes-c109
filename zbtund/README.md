# zbtund（未定義命令の初期採取）

未定義命令の初期採取です。本書の第2章の材料になりました。対象は、未割り当てED符号化（N群）、HLを使わない命令へのDD／FDプリフィクス前置（P群）、IXH・IYL等の未定義半レジスタ操作（Q群）、ブロック符号の間に位置するED A4／ED B5（R群）です。

## ファイル

- ZBTUND.MAC：テスト表の草案（ZBENCH.COMへは未リンク）。実際の採取は下記の群ごとの単体プログラムで行いました
- ZBUNN.COM（N群）／ZBUNP.COM（P群）／ZBUNQ.COM（Q群）／ZBUNR.COM（R群）：群ごとの単体プログラム。対応するソースはZBTUNN.MAC／ZBTUNP.MAC／ZBTUNQ.MAC／ZBTUNR.MACです
- ZBUP1.COM／ZBUP12.COM／ZBUP2.COM／ZBUP34.COM／ZBUPA.COM／ZBUPB.COM：P群を分割した単体プログラム。対応するソースはZBTUP1.MAC／ZBTUP12.MAC／ZBTUP2.MAC／ZBTUP34.MAC／ZBTUPA.MAC／ZBTUPB.MACです

採取はZ80／R800の両モードです。R800ではED 82だけがNOPでない例外でした（zbedで別途採取）。

## 出力の読み方

ZBENCHと同じケース行の形です（commonのREADMEを見てください）。ケースIDの先頭文字が群（N／P／Q／R）です。全ケースとも「何も起きない（レジスタもメモリも初期値のまま）」が予測で、初期値はソースの表に入っています。実行後の行が初期値と一致していればNOP、どこかが変わっていれば、その命令に実動作があるという結果です。MEMのダイジェストが変わっていればメモリへの書き込みがあります。
