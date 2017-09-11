パラメータを指定して各利用サービスに関連した値を参照できます。プラグインによる対応サービスの拡張時に、**title** や **url** 以外の内容を出力したい場合などにも利用できます。

### 使い方
```html
<mt:OtherProfiles>
    <mt:If name="__first__">
<div class="widget-elsewhere widget">
    <h3 class="widget-header">利用サービス一覧</a></h3>
    <div class="widget-content">
        <ul>
    </mt:If>
            <li class="service-<$mt:OtherProfileVar name="type"$>"><a href="<$mt:OtherProfileVar name="uri" escape="html"$>"><$mt:OtherProfileVar name="label" escape="html"$></a></li>
    <mt:If name="__last__">
        </ul>
    </div>
</div>
    </mt:If>
</mt:OtherProfiles>
```

### モディファイア

#### name
出力したいパラメータの種類を指定します。このモディファイアは必須です。

|パラメータ | 出力内容 |
| --- | --- |
|type | 利用サービスを識別するための ID を出力します。例えば Twitter なら twitter と出力します。|
|label | 利用サービス名を出力します。|
|ident | 利用サービスを Movable Type に登録する際に入力した、利用サービス上でのユーザー ID を出力します。|
|uri | 利用サービス上でのユーザープロフィールページ URL を出力します。|

例えば、利用サービス名を出力する場合は name="label" を指定します。

```html
<$mt:OtherProfileVar name="label"$>
```
