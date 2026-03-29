# SPARQLとは
SPARQL(SPARQL Protocol and RDF Query Language)は、RDFデータの検索に利用するクエリ言語です。

UEC Atlasでは、他にJSON-LD形式の固定データを提供していますが、SPARQLによるクエリでは、データの関係をもとにしてより柔軟にクエリを行い、必要なデータだけを取得することができます。

UEC Atlasでは、 https://uec-atlas.org/sparql にてデータをSPARQL形式でクエリできるエンドポイントを提供しています。

また、SPARQLクエリのテスト用に、[YASGUI](https://github.com/TriplyDB/YASGUI)をベースとした[Playground](https://uec-atlas.org/sparql-playground/)も用意しておりますので、合わせてご利用ください。

なお、処理時間が長くなる複雑なクエリではサーバー処理がタイムアウトにより中断される可能性がありますので、あらかじめご了承ください。

## 使用できる述語
データモデルの詳細は、[Ontology ページ](https://uec-atlas.org/docs/ontology/)にて公開しています。

JSON-LDにおけるキーと異なる名称が使われる場合があるため、必ず事前にドキュメントをご確認ください。

また、schema.org 等の一般に利用されるオントロジーの語彙が利用される場合や、複数の語彙で同一の関係を参照できる場合があります。

## 言語つき文字列のクエリ
ほとんどのオブジェクトの`name`属性のように、国際化に対応する形式で文字列を管理している場合があります。
```json
{
  "name": {
    "en": "Media Science and Engineering Program",
    "ja": "メディア情報学プログラム"
  }
}
```
JSON-LD形式での取得時には`name.en`/`name.ja`としてそのまま取得できますが、SPARQLで利用するときはRDFの言語タグつき文字列リテラルに変換されます。

言語タグは、`@言語`の形式で示され、例えば以下のように利用します。
```sparql
PREFIX schema: <http://schema.org/>
PREFIX uao: <https://uec-atlas.org/ontology/>

SELECT ?org WHERE {
  ?org a uao:EducationProgram;
       schema:name "メディア情報学プログラム"@ja.
}
```
クエリに利用する際は、言語タグを付けないと一致するデータを取得できませんので、ご注意ください。