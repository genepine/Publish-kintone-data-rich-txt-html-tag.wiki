1. Publish-kintone-dataプラグインをWordPressに設置・設定する。
1. KintoneでアプリにRich Text form を設置、内容を記載して保存。
1. Publish-kintone-dataでWordPressのClassic Editorに出力。
1. WordPressの投稿に出力されるHTMLタグの解析結果。

**これです**

![](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-Rich-Text-Form.png)
---

**結果**

* アンダーライン `<u>`タグ　非推奨要素 [http://www.htmq.com/html/u.shtml](http://www.htmq.com/html/u.shtml)

* 文字色・背景色　`<span>`タグになるのみで、反映されない
```vb
Kintoneで保存(承認フローを完了に)しても反映されない
しかしWordPress側で下書きを公開、Publish Kintone Data の機能でBulk Updateすると反映される
```
* 文字の大きさ `<font>`タグ　非推奨要素 [http://www.htmq.com/html/font.shtml](http://www.htmq.com/html/font.shtml)

* 打ち消し線 `<strike>`タグ　非推奨要素 [http://www.htmq.com/html/strike.shtml](http://www.htmq.com/html/strike.shtml)

---

```vb
<div>普通のテキスト</div>
```
![普通のテキスト](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-normal-text.png)
---

```vb
`<div><b>テキストにBOLD</b></div>`
---

対策(Katarawaテーマ) CSS
```vb
.p-entry-content b{
	font-weight:none;
	font-weight:bold;
}
```

![テキストにBOLD](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-bold.png)
---

```vb
<div><i>イタリック斜体</i></div>
```
対策(Katarawaテーマ) CSS
```vb
.p-entry-content i{
	font-style:none;
	font-style:italic;
}
```

![イタリック斜体](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-italic.png)
---

```vb
<div><u>アンダーライン</u></div>
```
対策(Katarawaテーマ) CSS
```vb
.p-entry-content u{
	text-decoration:none;
	text-decoration:underline;
}
```

![アンダーライン](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-underline.png)
---

```vb
<div><span>文字色</span></div>
```

_反映されない_



![文字色](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-color.png)
---

```vb
<div><span>文字背景色</span></div>
```

_反映されない_

![文字背景色](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-color-background.png)
---

文字色・背景色　反映されない　について

Kintoneで保存(承認フローを完了に)しても反映されない
しかしWordPress側の投稿を下書きから公開、またはPublish Kintone Data の機能でBulk Updateすると反映される
`<div><span style="background-color:rgb( 255 , 0 , 0 )">背景色</span></div>`

```vb
<div><font size="1">フォントサイズ小さい</font></div>
<div><font size="2">普通のテキスト</font></div>
 文字を選択してから「普通」を選択すると<font size="2">が指定される
<div><font size="4">フォントサイズやや大きい</font></div>
<div><font size="6">フォントサイズ大きい</font></div>
```

_反映されない CSSが100%になっている それをはずせば反映される_

対策(Katarawaテーマ) CSS
```vb
.p-entry-content font[size="1"]{
	font-size :80%;
}
.p-entry-content font[size="2"]{
	font-size :100%;
}
.p-entry-content font[size="4"]{
	font-size :120%;
}
.p-entry-content font[size="6"]{
	font-size :200%;
}

```

![フォントサイズ小さい](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-size-small.png)
![フォントサイズ普通](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-normal-text-selected.png)
![フォントサイズやや大きい](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-size-midium-large.png)
![フォントサイズ大きい](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-size-large.png)
---


```vb
<div><a href="https://www.motorino.co.jp/" target="_blank" rel="nofollow noopener noreferrer">リンク</a></div>
```

![リンク](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-link.png)

![リンク設定](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-link-setting.png)
---

```vb
<div>

<ul>
<li>リスト1</li>
<li>リスト2</li>
<li>リスト3</li>
</ul>
</div>
```
![リスト](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-list.png)
---

```vb
<div>
<ol>
<li>リスト番号1</li>
<li>リスト番号2</li>
<li>リスト番号3</li>
</ol>
</div>

```
![リスト番号](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-list-number.png)
---

```vb
<div>
<div style="margin-left:40px">インデント右</div>
</div>
```
![インデント右](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-indent-right.png)
---

```vb
<div>
<div style="text-align:left">左揃え</div>
</div>
```
![左揃え](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-align-left.png)
---

```vb
<div>
<div style="text-align:center">中央揃え</div>
</div>
```
![中央揃え](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-align-center.png)
---

```vb
<div>
<div style="text-align:right">右揃え</div>
</div>
```
![右揃え](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-align-right.png)
---

```vb
<div><strike>取り消し線</strike></div>
```
![取り消し線](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-strike.png)
---


```vb
<div><span><u>組み合わせ-アンダーライン-背景色</u></span></div>
```
_背景色のみ 反映されない_
![組み合わせ-アンダーライン-背景色](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-underline-background.png)
---

```vb
<div>
<div style="text-align:center">
<div><span><font size="6"><b>組み合わせ-BOLD-背景色黄-文字大-中央揃え</b></font></span></div>
</div>
</div>
```
_背景色 文字大のみ 反映されない_
![組み合わせ-BOLD-背景色黄-文字大-中央揃え](https://github.com/genepine/Publish-kintone-data-rich-txt-html-tag/blob/main/Kintone-text-bold-background-color-large-align-center.png)
---
