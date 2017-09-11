アクションの変更日時を出力します。

例えば、ブログサービスに記事を投稿した日時の表示には MTStreamActionDate タグを使用し、その記事にコメントが投稿された場合など、記事に更新のあった場合の日時をこのタグで出力します。

### 使い方
```html
<mt:ActionStreams lastn="15">
    <mt:If name="__first__">
<div class="widget-recent-action widget-recent widget">
    <h3 class="widget-header">最近 15 件のアクション</a></h3>
    <div class="widget-content">
        <ul>
    </mt:If>
            <li class="service-<$mt:var name="service_type"$>"><mt:StreamActionModifiedDate format="%H:%M"> - <a href="<$mt:StreamActionURL$>"><$mt:StreamActionTitle$></a></li>
    <mt:If name="__last__">
        </ul>
    </div>
</div>
    </mt:If>
</mt:ActionStreams>
```

### モディファイア

以下のページを参照してください。

[日付に関するテンプレートタグのモディファイア](http://www.movabletype.jp/documentation/appendices/date-formats.html)
