![](https://raw.githubusercontent.com/wiki/nakamura196/portal_pro/images/standard.png)

中村覚, 国立国会図書館をめぐるデータオープン化の現状と展望 ～データの利活用促進に向けた取組～ 利活用サービスの実際, Japan Open Science Summit 2019, 2019.5.27

![](https://raw.githubusercontent.com/wiki/nakamura196/portal_pro/images/lod.png)

前田朗, 中村覚, 東京大学学術資産等アーカイブズポータルの構築プロジェクト, Code4Lib JAPANカンファレンス2019, 2019.9.8

## コレクション別活用事例

### 附属図書館

#### U-PARL漢籍・碑帖拓本資料

* 法帖の異版比較支援プロトタイプシステム
    * [試作サイト](https://nakamura196.github.io/narita/)
    * 中村覚, 成田健太郎, 永井正勝, Linked Data化した典拠データとIIIFを用いた法帖の異版比較支援システムの開発, じんもんこん2018論文集   2018 297-302   2018年12月, http://id.nii.ac.jp/1001/00192390/


* 千字文に対するIIIF画像とTEIテキストの関連づけ
    * [IIIF & TEI Viewer](https://tei-eaj.github.io/aozora_tei/tools/visualization/facs/?url=https://archdataset.dl.itc.u-tokyo.ac.jp/collections/uparl/text/xml/4766a434-369e-4c07-8f28-39dc0989f19b.xml&textDirection=vertical#dest_pos)


### 総合図書館

#### 石本コレクション

* 石本コレクションの[解説内容](https://iiif.dl.itc.u-tokyo.ac.jp/repo/s/ishimoto/page/about)の補足
    * https://nakamura196.github.io/portal_pro/usage/ishimoto/
    
#### 直江状
* IIIF画像とTEIテキストの関連づけ
    * [IIIF & TEI Viewer](https://tei-eaj.github.io/aozora_tei/tools/visualization/facs/?url=https://archdataset.dl.itc.u-tokyo.ac.jp/collections/naoe/text/xml/daaf81b0-f1a7-435c-9216-a8fb56390887.xml&textDirection=vertical#dest_pos)
    * [IIIF Annotations](http://da.dl.itc.u-tokyo.ac.jp/mirador/?manifest=https://iiif.dl.itc.u-tokyo.ac.jp/omekac/oa/collections/8/manifest.json&annotationState=on)

#### 源氏物語
* くずし字OCRの適用例
    * [IIIF Curation Viewer](http://codh.rois.ac.jp/software/iiif-curation-viewer/demo/?curation=https://raw.githubusercontent.com/nakamura196/genji/master/docs/kuronet/5008825ba0abc69f9cda5399eda3aa46.json&mode=annotation&lang=ja)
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

* Pinterestへのアップロード
    * https://www.pinterest.jp/na_kamura_1263/捃拾帖/

#### 百鬼夜行図

* 妖怪キュレーション: 複数の機関で公開されている資料の比較
    * http://icc.jp-r.com/app/#/?curation=https://mp.ex.nii.ac.jp/api/curation/json/61c9cf4e-add9-47c3-9b60-9e9d42959687
    * 参考: 顔貌コレクション http://codh.rois.ac.jp/face/

#### 松乃栄

* ニューラルスタイル変換
    * [Miradorで見る](https://nakamura196.github.io/genji/mirador2/index.html?manifest=https://api.myjson.com/bins/1aozay;https://api.myjson.com/bins/1aozay)
    * 参考：https://github.com/keras-team/keras

#### 明・弘治十八年八月二十日勅命

* IIIF画像とTEIテキストの関連づけ
    * [IIIF & TEI Viewer（アノテーション付き）]( https://tei-eaj.github.io/aozora_tei/tools/visualization/facs/?url=https://archdataset.dl.itc.u-tokyo.ac.jp/collections/chokumei/text/xml/43f80fa0-cc5d-45fe-9dee-152196995b92.xml&textDirection=vertical#dest_pos)
    * [IIIF Annotations](http://da.dl.itc.u-tokyo.ac.jp/mirador/?manifest=https://iiif.dl.itc.u-tokyo.ac.jp/omekac/oa/collections/1/manifest.json&annotationState=on)

### 柏図書館
#### 平賀譲デジタルアーカイブ

* 翻刻テキストの活用


### 法学政治学研究科・法学部
#### 東京大学法学部法制史資料室所蔵コレクション

* 翻刻テキストの活用
    * 目的: テキストデータを画像と関連づけて表示する。また、構造化データを用いた可視化を行う。
    * 手法: IIIF, TEI, 可視化
    * 結果：[実験サイト](https://nakamura196.github.io/gozen/)
    * 参考文献：Satoru Nakamura, Publication and Usage of TEI Data in UTokyo Digital Archives Development Project, The 18th annual Conference and Members Meeting of the Text Encoding Initiative Consortium, pp.232-233, 2018.
    
### 農学生命科学研究科・農学部
#### 農学生命科学図書館コレクション

* 建物鳥瞰圖の活用
    * 目的: 地図中の建物を移動する
    * 手法: IIIF, ICP, Storiiies
        * [IIIF Curation Viewer](http://codh.rois.ac.jp/software/iiif-curation-viewer/demo/?curation=https://mp.ex.nii.ac.jp/api/curation/json/e7cc6ba5-1bf6-4a64-9111-bbfad9ccd256&lang=ja)
        * [IIIF Converter](https://purl.org/dhn/i3/conv/convert2manifest4storiiies.html?curation=https://mp.ex.nii.ac.jp/api/curation/json/e7cc6ba5-1bf6-4a64-9111-bbfad9ccd256)
    * 結果: 

        * [IIIF Curation Comparison](http://iiif.nakamurasatoru.com/comp2/#/?curation=https://mp.ex.nii.ac.jp/api/curation/json/e7cc6ba5-1bf6-4a64-9111-bbfad9ccd256)
        * [Storiiies: Dynamic click-through](https://storiiies.cogapp.com/viewer?manifest=https://nakamura196.github.io/portal_pro/usage/agriculture/manifest.json)
        * [Storiiies: Linear single page](https://storiiies.cogapp.com/basic?manifest=https://nakamura196.github.io/portal_pro/usage/agriculture/manifest.json)
        * [Image Annotator](http://www.kanzaki.com/works/2016/pub/image-annotator?u=https://nakamura196.github.io/portal_pro/usage/agriculture/manifest.json)


***
       

## ポータルの活用事例

https://github.com/nakamura196/portal_pro/wiki/Gallery

