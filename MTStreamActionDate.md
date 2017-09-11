アクションの日時を出力します。

### 使い方
```html
<mt:ActionStreams>
<mt:DateHeader>
<div>
  <h3><$mt:StreamActionDate format="%b %d, %Y"$></h3>
  <ul>
</mt:DateHeader>
    <li class="service-<$mt:var name="service_type"$>"><mt:StreamActionDate format="%H:%M"> - <$mt:StreamAction$></li>
<mt:DateFooter>
  </ul>
</div>
</mt:DateFooter>
</mt:ActionStreams>
```

### モディファイア
以下のページを参照してください。

[日付に関するテンプレートタグのモディファイア](http://www.movabletype.jp/documentation/appendices/date-formats.html)