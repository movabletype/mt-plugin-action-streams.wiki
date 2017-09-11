アクションの ID を出力します。

### 使い方
```html
<mt:ActionStreams>
<mt:DateHeader>
<div>
  <h3><$mt:StreamActionDate format="%b %d, %Y"$></h3>
  <ul>
</mt:DateHeader>
    <li id="action-<$mt:StreamActionID$>" class="service-<$mt:var name="service_type"$>"><mt:StreamActionDate format="%H:%M"></abbr> - <$MTStreamAction$></li>
<mt:DateFooter>
  </ul>
</div>
</mt:DateFooter>
</mt:ActionStreams>
```
