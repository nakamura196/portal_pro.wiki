[Japan Search 非公式サポートページ](https://www.kanzaki.com/works/ld/jpsearch/)を参考に作成しています。

## いろいろな利用のための材料

### Online

<table>
    <tr valign="top">
        <td width="50%"><a href="https://nakamura196.github.io/portal_pro/kwitem-frequency/">キーワードの年別出現回数</a><br>アイテムタイトルもしくは文字列値に含まれるキーワードを検索し、年別にグラフ化<br/><br><a href="https://nakamura196.github.io/portal_pro/kwitem-frequency/"><img width="100%" src="https://github.com/nakamura196/portal_pro/wiki/images/kwitem-frequency.png"></a></td>
        <td width="50%"><a href="https://w3id.org/dhj/msearch/">IIIFマニフェスト検索</a><br>東京大学学術資産等アーカイブズポータルに登録されているIIIFマニフェストを検索し、IIIFコレクションを生成<br/><br><a href="https://w3id.org/dhj/msearch/"><img width="100%" src="https://github.com/nakamura196/portal_pro/wiki/images/iiif-manifest.png"></a></td>
    </tr>
<tr valign="top">
        <td width="50%"><a href="https://nakamura196.github.io/portal_pro/fedquery">外部エンドポイント（Japan Search）との統合クエリ</a><br/><br><a href="https://nakamura196.github.io/portal_pro/fedquery"><img width="100%" src="https://github.com/nakamura196/portal_pro/wiki/images/fedquery.png"></a><ul><li>タイトルに田中芳男を含む資料 <a href="https://nakamura196.github.io/portal_pro/snorql/?query=PREFIX+dct%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+jps%3A+%3Chttps%3A%2F%2Fjpsearch.go.jp%2Fterm%2Fproperty%23%3E%0D%0APREFIX+schema%3A+%3Chttp%3A%2F%2Fschema.org%2F%3E%0D%0ASELECT+DISTINCT+%3Fs+%3Ftitle+%3Forg+%3Fimage+WHERE+%7B%0D%0A++++%7B%0D%0A++++++++SERVICE+%3Chttps%3A%2F%2Fjpsearch.go.jp%2Frdf%2Fsparql%3E+%7B%0D%0A++++++++++%3Fs+rdfs%3Alabel+%3Ftitle+.%0D%0A++++++++++%3Ftitle+bif%3Acontains+%27%22%E7%94%B0%E4%B8%AD%E8%8A%B3%E7%94%B7%22%27+.+%0D%0A++++++++++%3Fs+jps%3AaccessInfo+%3FaccessInfo+.+%0D%0A++++++++++%3FaccessInfo+schema%3Aprovider+%3ForgUri.+%0D%0A++++++++++%3ForgUri+schema%3Aname+%3Forg.+%0D%0A++++++++++filter%28lang%28%3Forg%29+%3D+%22ja%22%29%0D%0A++++++++++optional+%7B+%3Fs+schema%3Aimage+%3Fimage.+%7D%0D%0A++++++++%7D%0D%0A++++%7D+UNION+%7B%0D%0A++++++%3Fs+dct%3Atitle+%3Ftitle.%0D%0A++++++%3Ftitle+bif%3Acontains+%27%22%E7%94%B0%E4%B8%AD%E8%8A%B3%E7%94%B7%22%27+.+%0D%0A++++++%3Fs+dcndl%3AdigitizedPublisher+%3Forg.%0D%0A++++++filter%28lang%28%3Forg%29+%3D+%22ja%22%29%0D%0A++++++optional+%7B+%3Fs+foaf%3Athumbnail+%3Fimage.+%7D%0D%0A++++%7D%0D%0A%7D+order+by+%3Forg">クエリ実行</a></li><li>タイトルに平賀譲を含む資料 <a href="https://nakamura196.github.io/portal_pro/snorql/?query=PREFIX+dct%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+jps%3A+%3Chttps%3A%2F%2Fjpsearch.go.jp%2Fterm%2Fproperty%23%3E%0D%0APREFIX+schema%3A+%3Chttp%3A%2F%2Fschema.org%2F%3E%0D%0ASELECT+DISTINCT+%3Fs+%3Ftitle+%3Forg+%3Fimage+WHERE+%7B%0D%0A++++%7B%0D%0A++++++++SERVICE+%3Chttps%3A%2F%2Fjpsearch.go.jp%2Frdf%2Fsparql%3E+%7B%0D%0A++++++++++%3Fs+rdfs%3Alabel+%3Ftitle+.%0D%0A++++++++++%3Ftitle+bif%3Acontains+%27%22%E5%B9%B3%E8%B3%80%E8%AD%B2%22%27+.+%0D%0A++++++++++%3Fs+jps%3AaccessInfo+%3FaccessInfo+.+%0D%0A++++++++++%3FaccessInfo+schema%3Aprovider+%3ForgUri.+%0D%0A++++++++++%3ForgUri+schema%3Aname+%3Forg.+%0D%0A++++++++++filter%28lang%28%3Forg%29+%3D+%22ja%22%29%0D%0A++++++++++optional+%7B+%3Fs+schema%3Aimage+%3Fimage.+%7D%0D%0A++++++++%7D%0D%0A++++%7D+UNION+%7B%0D%0A++++++%3Fs+dct%3Atitle+%3Ftitle.%0D%0A++++++%3Ftitle+bif%3Acontains+%27%22%E5%B9%B3%E8%B3%80%E8%AD%B2%22%27+.+%0D%0A++++++%3Fs+dcndl%3AdigitizedPublisher+%3Forg.%0D%0A++++++filter%28lang%28%3Forg%29+%3D+%22ja%22%29%0D%0A++++++optional+%7B+%3Fs+foaf%3Athumbnail+%3Fimage.+%7D%0D%0A++++%7D%0D%0A%7D+order+by+%3Forg">クエリ実行</a></li></ul></td>
        <td width="50%"><a href="https://nakamura196.github.io/portal_pro/freq">出現頻度の可視化</a><br/><br><a href="https://nakamura196.github.io/portal_pro/freq"><img width="100%" src="https://camo.githubusercontent.com/5d3069a3e04e36bb317892a06cec238df24974ac/68747470733a2f2f6e616b616d7572613139362e6769746875622e696f2f6a707365617263682f6173736574732f696d616765732f74696d656c696e652e6a7067"></a></td>
    </tr>
<tr valign="top">
        <td width="50%"><a href="https://observablehq.com/@nakamura196/sankey-diagram">Sankey Diagram</a><br>資料種別と提供部局の関係の可視化<br/><br><a href="https://observablehq.com/@nakamura196/sankey-diagram"><img width="100%" src="https://camo.githubusercontent.com/d9abb5b2b474c0e37728abedb9ba722f8b6e4f24/687474703a2f2f64336a732e6f72672f65782f73616e6b65792e706e67"></a></td>
        <td width="50%"><a href="https://observablehq.com/@nakamura196/tidy-tree">Tidy Tree</a><br>資料種別、コレクション、提供部局の関係の可視化<br/><br><a href="https://observablehq.com/@nakamura196/tidy-tree"><img width="100%" src="https://camo.githubusercontent.com/edf0bcf9d8898a717b0802fb36f3b24049071db8/687474703a2f2f64336a732e6f72672f65782f747265652d7a6f6f6d2e706e67"/></a></td>
    </tr>
<tr valign="top">
        <td width="50%"><a href="https://observablehq.com/@nakamura196/collapsible-tree">Collapsible Tree Layout</a><br>資料種別、コレクション、提供部局の関係の可視化<br/><br><a href="https://observablehq.com/@nakamura196/collapsible-tree"><img width="100%" src="https://camo.githubusercontent.com/edf0bcf9d8898a717b0802fb36f3b24049071db8/687474703a2f2f64336a732e6f72672f65782f747265652d7a6f6f6d2e706e67"/></a></td>
        <td width="50%"><a href="https://observablehq.com/@nakamura196/zoomable-sunburst">Zoomable Sunburst</a><br>資料種別、コレクション、提供部局の関係の可視化<br/><br><a href="https://observablehq.com/@nakamura196/zoomable-sunburst"><img width="100%" src="https://camo.githubusercontent.com/1415e2af369262e466534480edbc7baa883e5b58/687474703a2f2f64336a732e6f72672f65782f73756e62757273742e706e67"></a></td>
    </tr>
</tr>
<tr valign="top">
        <td width="50%"><a href="https://observablehq.com/@nakamura196/zoomable-circle-packing">Zoomable Circle Packing</a><br>資料種別、コレクション、提供部局の関係の可視化<br/><br><a href="https://observablehq.com/@nakamura196/zoomable-circle-packing"><img width="100%" src="https://camo.githubusercontent.com/428c04c95f2a18ce7178d9d6135f1eab8df10ebd/687474703a2f2f64336a732e6f72672f65782f7061636b2e706e67"/></a></td>
        <td width="50%"><a href="https://observablehq.com/@nakamura196/nested-treemap">Nested Treemap</a><br>資料種別、コレクション、提供部局の関係の可視化<br/><br><a href="https://observablehq.com/@nakamura196/nested-treemap"><img width="100%" src="https://camo.githubusercontent.com/e6612268ca90a8c2f6d1da62f85d7d86616c37de/687474703a2f2f64336a732e6f72672f65782f747265656d61702e706e67"/></a></td>
    </tr>
<tr valign="top">
        <td width="50%"><a href="https://observablehq.com/@nakamura196/zoomable-icicle">Zoomable Icicle</a><br>資料種別、コレクション、提供部局の関係の可視化<br/><br><a href="https://observablehq.com/@nakamura196/zoomable-icicle"><img width="100%" src="https://camo.githubusercontent.com/48f41725f95dad3f65f65e5f47c1b70e932be48c/687474703a2f2f64336a732e6f72672f65782f706172746974696f6e2d7a6f6f6d2e706e67"/></a></td>
<!-- 
<td width="50%"><a href="https://portal-pro.dl.itc.u-tokyo.ac.jp/calendar/#/">カレンダー検索</a><br/><br><a href="https://portal-pro.dl.itc.u-tokyo.ac.jp/calendar/#/"><img width="100%" src="https://fullcalendar.io/docs/showNonCurrentDates-false.png"/></a></td> -->
<td width="50%"><a href="https://portal-pro.dl.itc.u-tokyo.ac.jp/poster/#/">ポスター検索</a><br>東京大学学術資産等アーカイブズポータルで公開されているポスターを一覧できます。<br/><br><a href="https://portal-pro.dl.itc.u-tokyo.ac.jp/poster/#/"><img width="100%" src="https://da.dl.itc.u-tokyo.ac.jp/portal/sites/default/files/styles/thumbnail/public/2019-05/1332748029645.jpg"/></a></td>
    </tr>
<tr valign="top">
<td width="50%"><a href="https://nakamura196.github.io/portal_pro/puzzle">Puzzle</a><br/><br><a href="https://nakamura196.github.io/portal_pro/puzzle"><img width="100%" src="https://raw.githubusercontent.com/wiki/nakamura196/jpsearch/images/puzzle.png"/></a></td>
    </tr>
    </table>

* ヒストグラム
  * [コレクション](https://nakamura196.github.io/portal_pro/collections)
  * [機関](https://nakamura196.github.io/portal_pro/providers)
  * [種別](https://nakamura196.github.io/portal_pro/types)

### Batch

<table>
    <tr valign="top">
        <td width="50%"><a href="https://nakamura196.github.io/vis_ut/">Visualization powered by Public Domain Release 2016 - The New York Public Library<br/><br><a href="https://nakamura196.github.io/vis_ut/"><img width="100%" src="https://camo.githubusercontent.com/5ec90c347bbe777763daa83efacfbe084d6239eb/68747470733a2f2f7075626c6963646f6d61696e2e6e79706c2e6f72672f70642d76697375616c697a6174696f6e2f696d672f70645f62616e6e65725f6d61676e69666965642e706e67"></a></td>
        <td width="50%"><a href="https://nakamura196.github.io/portal_pro/wordcloud">Word Cloud<br/><br><a href="https://nakamura196.github.io/portal_pro/wordcloud"><img width="100%" src="https://camo.githubusercontent.com/f2c71c540f16e8cc81cde8afbff95dd8b6c23ee1/687474703a2f2f64336a732e6f72672f65782f636c6f75642e706e67"></a></td>
    </tr>
<tr valign="top">
        <td width="50%"><a href="http://portal-i.dl.itc.u-tokyo.ac.jp/#/">UTDA画像検索</a><br/>東京大学学術資産等アーカイブズポータルで公開されている画像を検索できます。<br><br><a href="http://portal-i.dl.itc.u-tokyo.ac.jp/#/"><img width="100%" src="http://portal-i.dl.itc.u-tokyo.ac.jp/static/img/bg7.231d4fce.jpg"></a></td>
        <td width="50%"><a href="https://nakamura196.github.io/portal_pro/transitions">Image Transitions with D3 + Primitive<br/><br><a href="https://nakamura196.github.io/portal_pro/transitions"><img width="100%" src="https://raw.githubusercontent.com/wiki/nakamura196/portal_pro/images/transitions.gif"></a></td>
    </tr>
<tr valign="top">
        <td width="50%"><a href="http://da.dl.itc.u-tokyo.ac.jp/mirador/?manifest=https://nakamura196.github.io/portal_pro/mosaic/output/manifest.json&sidePanelOptions=on">Photo Mosaic</a><br><br><a href="http://da.dl.itc.u-tokyo.ac.jp/mirador/?manifest=https://nakamura196.github.io/portal_pro/mosaic/output/manifest.json&sidePanelOptions=on"><img width="100%" src="https://raw.githubusercontent.com/wiki/nakamura196/portal_pro/images/mosaic.gif"></a></td>
    </tr>
</table>

### [Google Cloud Natural Language API](https://cloud.google.com/natural-language/?hl=ja)の利用

* [Map Search](https://nakamura196.github.io/portal_pro/map)
* [Timeline](https://nakamura196.github.io/portal_pro/timeline)
* [エンティ一覧](https://nakamura196.github.io/portal_pro/entity)

## その他

<table>
    <tr valign="top">
        <td width="50%"><a href="https://github.com/nakamura196/portal_pro/wiki/Unity%E3%83%BB3D%E3%83%BBAR#virtual-3d-gallery-using-iiif-and-threejs">Virtual 3D gallery using IIIF and Three.js<br/><br><a href="https://github.com/nakamura196/portal_pro/wiki/Unity%E3%83%BB3D%E3%83%BBAR#virtual-3d-gallery-using-iiif-and-threejs"><img width="100%" src="https://github.com/nakamura196/portal_pro/wiki/images/test.mov.gif"></a></td>
        <td width="50%"><a href="https://github.com/nakamura196/portal_pro/wiki/Unity%E3%83%BB3D%E3%83%BBAR#ar">AR<br/><br><a href="https://github.com/nakamura196/portal_pro/wiki/Unity%E3%83%BB3D%E3%83%BBAR#ar"><img width="100%" src="https://github.com/nakamura196/portal_pro/wiki/images/demo.png"></a></td>
    </tr>
</table>

* [Unity・3D・AR](https://github.com/nakamura196/portal_pro/wiki/Unity%E3%83%BB3D%E3%83%BBAR)
