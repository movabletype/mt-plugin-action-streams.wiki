アクションのタイトルを出力します。

### 使い方
```html
<mt:ActionStreams lastn="15">
    <mt:If name="__first__">
<div class="widget-recent-action widget-recent widget">
    <h3 class="widget-header">最近 15 件のアクション</a></h3>
    <div class="widget-content">
        <ul>
    </mt:If>
            <li class="service-<$mt:var name="service_type"$>"><a href="<$mt:StreamActionVia$>"><$mt:StreamActionTitle$></a></li>
    <mt:If name="__last__">
        </ul>
    </div>
</div>
    </mt:If>
</mt:ActionStreams>
```
