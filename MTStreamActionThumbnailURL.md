アクションに含まれる写真やムービーのサムネイル画像を出力します。

出力されるサービスは限られており、対応していないサービスの場合は何も出力しません。

### 使い方
```html
<mt:ActionStreams>
<mt:DateHeader>
<div>
  <h3><$mt:StreamActionDate format="%b %d, %Y"$></h3>
  <ul>
</mt:DateHeader>
    <li class="service-<$mt:var name="service_type"$>">
      <mt:StreamActionDate format="%H:%M"> - <$MTStreamAction$>
    <mt:If tag="StreamActionThumbnailURL">
      <div class="picture">
        <img alt="<$mt:StreamActionTitle$> のサムネイル" src="<$mt:StreamActionThumbnailURL$>" />
      </div>
    </mt:If>
    </li>
<mt:DateFooter>
  </ul>
</div>
</mt:DateFooter>
</mt:ActionStreams>
```
