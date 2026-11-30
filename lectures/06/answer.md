# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル: 基礎

- やったこと:

`app/mcp_server.py` に以下の1行を追加し、既存の `get_lecture_summary` 関数をMCPツールとして公開した。

`server.tool()(tools.get_lecture_summary)`

エージェント側のコードや設定ファイルは変更せず、`--list-tools` と `--trace` を用いて動作確認を行った。

- 結果:

変更前はモデルに見えているツールが1個だったが、変更後は2個となり、`glossary_get_lecture_summary` が追加された。

「第2回では何を学びますか？」と質問したところ、`glossary_get_lecture_summary` が引数 `lecture: 2` で呼び出され、取得した講義内容をもとに回答が生成された。

また、`uv run pytest -q` を実行した結果、21件すべてのテストが通過した。

- 気づき・疑問:

コードを1行追加しただけで、ツール名だけでなく、説明文や引数の型まで自動的に表示されたことが興味深かった。既存の関数に定義されているdocstringや型ヒントを利用して、ツールの情報を公開できる仕組みだと理解した。

また、エージェント側のコードや設定を変更することなく、新しいツールを認識して利用できることから、ツールの実装とエージェントを分離して管理できることがMCPのメリットだと感じた。