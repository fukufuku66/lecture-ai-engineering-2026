
# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング'})
  - [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': '"What is versioning?" Amazon S3'})
- 気づき・疑問：MCPを利用することで、エージェント本体のコードを変更せず、設定ファイルへの追記だけで外部のツールを利用できることが分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に `server.tool()(tools.get_lecture_summary)` を追加した。
- 結果：ツール数が7個から8個に増加した。「第2回では何を学びますか？」という質問に対して、glossary_get_lecture_summary が呼び出され、講義内容について回答が生成された。また、22件のテストがすべて成功した。
- 気づき・疑問：MCPサーバー側に1行追加するだけで、エージェント側を変更せずに新しいツールを利用できることが分かった。ツールが増えた場合に、モデルが適切なツールを選択するためにはどのような工夫が必要なのか気になった。
