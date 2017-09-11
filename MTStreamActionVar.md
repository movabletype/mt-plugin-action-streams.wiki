パラメータを指定して各アクションに関連した値を参照できます。プラグインによる対応サービスの拡張時に、**title** や **url** 以外の内容を出力したい場合などにも利用できます。

### 使い方
```html
<mt:ActionStreams lastn="15">
    <mt:If name="__first__">
<div class="widget-recent-action widget-recent widget">
    <h3 class="widget-header">最近 15 件のアクション</a></h3>
    <div class="widget-content">
        <ul>
    </mt:If>
            <li class="service-<$mt:var name="service_type"$>"><a href="<$mt:StreamActionVar name="url"$>"><$mt:StreamActionVar name="title"$></a></li>
    <mt:If name="__last__">
        </ul>
    </div>
</div>
    </mt:If>
</mt:ActionStreams>
```

### モディファイア
| パラメータ | 出力内容 |
|---|---|
| title | アクションのタイトルを出力します。内容は MTStreamActionTitle ファンクションタグと同じです。 |
| url | アクションの詳細を確認できるページの URL を出力します。内容は MTStreamActionVia ファンクションタグと同じです。 |

この他に、各サービスごとに設定されたパラメータを指定できます。詳しくはドキュメント: [独自の Action Streams プラグインを作成する](http://www.movabletype.jp/documentation/actionstreams/building_action_streams_plugin.html)を参照ください。