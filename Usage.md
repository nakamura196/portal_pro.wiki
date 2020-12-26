![](https://raw.githubusercontent.com/wiki/nakamura196/portal_pro/images/standard.png)

中村覚, 国立国会図書館をめぐるデータオープン化の現状と展望 ～データの利活用促進に向けた取組～ 利活用サービスの実際, Japan Open Science Summit 2019, 2019.5.27

![](https://raw.githubusercontent.com/wiki/nakamura196/portal_pro/images/lod.png)

前田朗, 中村覚, 東京大学学術資産等アーカイブズポータルの構築プロジェクト, Code4Lib JAPANカンファレンス2019, 2019.9.8

## コレクション別活用例

### アジア研究図書館

#### 碑帖拓本コレクション

* 法帖の異版比較支援プロトタイプシステム
    <!-- * [試作サイト](https://nakamura196.github.io/narita/) -->
    * 中村覚, 成田健太郎, 永井正勝, Linked Data化した典拠データとIIIFを用いた法帖の異版比較支援システムの開発, じんもんこん2018論文集   2018 297-302   2018年12月, http://id.nii.ac.jp/1001/00192390/


* 千字文に対するIIIF画像とTEIテキストの関連づけ
    * [IIIF & TEI Viewerでみる](https://tei-eaj.github.io/aozora_tei/tools/visualization/facs/?url=https://archdataset.dl.itc.u-tokyo.ac.jp/collections/uparl/text/xml/4766a434-369e-4c07-8f28-39dc0989f19b.xml&textDirection=vertical#dest_pos)

#### Digital Resources for Egyptian Studies

* Hieratische Paläographie DB
    * https://moeller.jinsha.tsukuba.ac.jp/
    * A retrieval system for hieratic scripts; it uses IIIF format images (owned by the Asian Research Library of the University of Tokyo) of Georg Möller's Hieratische Paläographie (1909–36).
    * Masakatsu Nagai, Toshihito Waki, Yona Takahashi, Satoru Nakamura, Update: Hieratic Database Project (with IIIF system), Ägyptologische „Binsen“-Weisheiten IV   2019年12月11日, https://aku.uni-mainz.de/aegyptologische-binsen-weisheiten-iv/

### 総合図書館

#### 石本コレクション

* 石本コレクションの[解説内容](https://iiif.dl.itc.u-tokyo.ac.jp/repo/s/ishimoto/page/about)に対する補足
    * [試作サイト](https://nakamura196.github.io/portal_pro/usage/ishimoto/)
    
#### 直江状
* IIIF画像とTEIテキストの関連づけ
    * [IIIF & TEI Viewerでみる](https://tei-eaj.github.io/aozora_tei/tools/visualization/facs/?url=https://archdataset.dl.itc.u-tokyo.ac.jp/collections/naoe/text/xml/daaf81b0-f1a7-435c-9216-a8fb56390887.xml&textDirection=vertical#dest_pos)
    * [Miradorでアノテーションをみる](http://da.dl.itc.u-tokyo.ac.jp/mirador/?manifest=https://iiif.dl.itc.u-tokyo.ac.jp/omekac/oa/collections/8/manifest.json&annotationState=on)

#### 源氏物語
* くずし字OCRの適用例
    * [IIIF Curation Viewerでみる](http://codh.rois.ac.jp/software/iiif-curation-viewer/demo/?curation=https://raw.githubusercontent.com/nakamura196/genji/master/docs/kuronet/5008825ba0abc69f9cda5399eda3aa46.json&mode=annotation&lang=ja)
    * 参考：くずし字OCR http://codh.rois.ac.jp/char-shape/OCR/

* デジタル源氏物語：古典籍を利用した教育・研究活動の一助となる環境の提案
    * https://genji.dl.itc.u-tokyo.ac.jp/

#### 田中芳男・博物学コレクション
* 電子展示『捃拾帖』：貼り込み資料に対する検索
    * https://kunshujo.dl.itc.u-tokyo.ac.jp/
    * 中村 覚, IIIFとオープンデータを用いた『捃拾帖』内容検索システムの開発, デジタルアーカイブ学会誌   3(2) 155-158   2019年3月, http://dx.doi.org/https://doi.org/10.24506/jsda.3.2_155

* 貼り込み資料画像検索プロトタイプ：深層学習を用いた貼り込み資料の自動抽出と物体認識、および類似画像検索
    * http://kunshujo-i.dl.itc.u-tokyo.ac.jp/
    * NAKAMURA Satoru, Development of Content Retrieval System of Scrapbook “Kunshujo” using IIIF and Deep Learning, 2019 IIIF Conference      2019年6月, https://iiif.io/event/2019/goettingen/program/38/

<!-- 
* Pinterestへのアップロード
    * https://www.pinterest.jp/na_kamura_1263/捃拾帖/
    -->

#### 百鬼夜行図

* 複数の機関で公開されている資料の比較
    * [試作サイト](https://nakamura196.github.io/icc2/?curation=https://mp.ex.nii.ac.jp/api/curation/json/528810d2-4e28-4a46-910c-c9b517f86943)
    * 参考: 顔貌コレクション http://codh.rois.ac.jp/face/
    * 参考: 怪異・妖怪画像データベース http://www.nichibun.ac.jp/YoukaiGazouMenu/

#### ピラネージ画像データベース Opere di Giovanni Battista Piranesi

* ピラネージ画像データベース拡張版：ローマ地図や地名からの検索、主題別の検索、コンコーダンス表、碑文情報といったリニューアル前のDBにあった機能の復活
    * https://piranesi.dl.itc.u-tokyo.ac.jp/

#### 松乃栄

* ニューラルスタイル変換
    * [Miradorで見る](https://nakamura196.github.io/genji/mirador2/index.html?manifest=https://api.myjson.com/bins/1aozay;https://api.myjson.com/bins/1aozay)
    * 参考：https://github.com/keras-team/keras

#### 明・弘治十八年八月二十日勅命

* IIIF画像とTEIテキストの関連づけ
    * [IIIF & TEI Viewerでみる](https://tei-eaj.github.io/aozora_tei/tools/visualization/facs/?url=https://archdataset.dl.itc.u-tokyo.ac.jp/collections/chokumei/text/xml/43f80fa0-cc5d-45fe-9dee-152196995b92.xml&textDirection=vertical#dest_pos)
    * [Miradorでアノテーションをみる](http://da.dl.itc.u-tokyo.ac.jp/mirador/?manifest=https://iiif.dl.itc.u-tokyo.ac.jp/omekac/oa/collections/1/manifest.json&annotationState=on)

#### Fragment of an Address to the Jews

* 透過光画像を使ったIIIFアプリケーション
    * https://utda.github.io/shelly/

### 柏図書館
#### 平賀譲デジタルアーカイブ

* 軍艦オントロジーの構築
    * [試作サイト](https://nakamura196.github.io/hiraga_lod/ontology/)
    * 中村覚, Linked Dataを用いた軍艦オントロジーの構築と平賀譲デジタルアーカイブへの活用, 人文科学とコンピュータシンポジウム2017   2017 133-138   2017年12月, http://id.nii.ac.jp/1001/00184647/

### 法学政治学研究科・法学部
#### 東京大学法学部法制史資料室所蔵コレクション

* 御前落居記録に関するデータの可視化
    * [試作サイト](https://nakamura196.github.io/gozen/)
    * Satoru Nakamura, Publication and Usage of TEI Data in UTokyo Digital Archives Development Project, The 18th annual Conference and Members Meeting of the Text Encoding Initiative Consortium, pp.232-233, 2018.

### 工学系研究科・工学部, 総合文化研究科・教養学部

#### 大日本海志編纂資料

* 「起絵図」のIIIF実装
    * https://utda.github.io/kaishi/
    
### 農学生命科学研究科・農学部
#### 農学生命科学図書館コレクション

* IIIFを用いた建物鳥瞰圖の移動
    * [Storiiiesでみる](https://storiiies.cogapp.com/viewer?manifest=https://nakamura196.github.io/portal_pro/usage/agriculture/manifest.json)
    * 参考：https://storiiies.cogapp.com/
    * 参考2：[ICVでみる](http://codh.rois.ac.jp/software/iiif-curation-viewer/demo/?curation=https://nakamura196.github.io/portal_pro/usage/agriculture/curation.json&mode=annotation)
    * 参考3：[ICMSでみる](http://toyo-bunko.github.io/app-suikeichuuzu/map/?curation=https://nakamura196.github.io/portal_pro/usage/agriculture/curation.json)
    * 参考4：[ICCでみる](https://nakamura196.github.io/icc2/search/?u=https://nakamura196.github.io/portal_pro/usage/agriculture/curation.json)

### 教育学研究科・教育学部
#### 富士川文庫

* 富士川文庫デジタル連携プロジェクト
    * http://www.kulib.kyoto-u.ac.jp/rdl/digital_fujikawa/
    * 京都大学図書館機構と慶應義塾大学メディアセンターによる、富士川文庫のWeb上での統合を目指したプロジェクト
    * 西岡千文. IIIFを利用した富士川文庫資料の再統合の試み, じんもんこん2018論文集, Vol.2018, pp.291-296, 2018.12.

***
       

## ポータルの活用事例

https://github.com/nakamura196/portal_pro/wiki/Gallery

