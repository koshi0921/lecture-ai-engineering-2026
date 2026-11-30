# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：app.agent --list-tools は `tools.search_materials` 未定義でエラー。app.mcp_agent --list-tools は `glossary_search_glossary`
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：MCPサーバーを設定に追加すると、エージェントが使えるツールが増え、ツール名にはサーバー名が付く。`app.agent` は `search_materials` が未定義で失敗したが、MCP版はサーバーからツールを取得して動作した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加し、用語集MCPサーバーから講義要約ツールを公開した。
- 結果：ツール一覧が7個から8個になり、`glossary_get_lecture_summary` が追加された。「第2回では何を学びますか？」への質問では `glossary_get_lecture_summary({'lecture': 2})` が呼び出され、第2回の講義要約をもとに回答した。
- 気づき・疑問：関数本体やエージェント側を変更しなくても、MCPサーバーに関数を登録すれば、クライアントが起動時にツールを取得して利用できる。
