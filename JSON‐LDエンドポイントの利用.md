# JSON-LDとは
JSON-LD([JSON for Linked Data](https://json-ld.org/))とは、JSONを利用したLinked Dataの表現形式です。

特有のフィールドが構造の定義に利用される以外は、通常のJSON形式としてパース可能です。

UEC Atlasでは、各データは `https://uec-atlas.org/data/...path` においてJSON-LD形式で取得可能です。

なお、`uar:`以下へのリクエストで、`Accept`ヘッダーにおいてHTMLを要求していないものもこのJSON-LDエンドポイントにリダイレクトされます。

[Data Repository](https://uec-atlas.org/page/)内の各ページにおいても、データのプレビューおよびリンクを表示していますので、ご利用ください。

## 各データ種別の全件取得
データ集は、Hydra及びVoIDに沿ったJSON-LDとして提供されます。

`https://uec-atlas.org/data/{education,organizations,people,spatial}/`(index) では、データのID一覧を取得することができます。

`https://uec-atlas.org/data/{education,organizations,people,spatial}/all` では、内容を含む全データを取得することができます。
データの種類によっては容量が大きくなることもありますので、利用時にはご注意ください。