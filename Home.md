こちらは、UEC AtlasのWikiページです。
UEC Atlasのデータを編集・利活用する方に向けた技術的な事項を記載しています。

データの利用にあたっては、あらかじめ利用規約をご確認ください。

- [このプロジェクトについて](http://uec-atlas.org/about/)
- [利用規約](http://uec-atlas.org/about/#terms)

---

このドキュメントでは、IRIを短縮表記するための接頭辞(Prefix)として以下を定義します。

| Prefix | URL |
| ------ | --- |
| `uar:` | `https://uec-atlas.org/resources/`|
| `uao:` | `https://uec-atlas.org/ontology/`|
| `uas:` | `https://uec-atlas.org/schema/`|

これらのPrefixを用いた表記が、各データにおけるID表記としても利用されます。
例えば、メディア情報学プログラムは `uar:organizations/5VDVCRYM` で管理されており、Prefixを展開した表記である https://uec-atlas.org/resources/organizations/5VDVCRYM として対応するデータを取得・閲覧することができます。

> [!NOTE]
> `uar:`以下のエンドポイントでは、リクエストの`Accept`ヘッダーが`text/html`を含む場合には閲覧用ページを、そうでない場合はデータそのものにリダイレクトします。
> ほとんどのデータはJSON-LD形式で定義されています。