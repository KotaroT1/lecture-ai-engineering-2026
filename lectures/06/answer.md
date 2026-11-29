# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：STEP 3 では URL の要約を頼んだだけなのに、モデルが fetch_fetch のあとに glossary_search_glossary({'query': 'MCP'}) も自分の判断で呼び、モデル応答が 3 回、入力が約 10,000 tokens と STEP 2 の約 2 倍になった。ツールが増えると、頼んでいない呼び出しでコストが増えることがあると分かった。また、AWS のツール名は aws_aws___search_documentation のように aws が 2 回付く。サーバー側のツール名がもともと aws___ で始まり、そこにサーバー名の aws_ が付くためだと考えられる。疑問：サーバーを増やすほど、すべてのツールの説明文が毎回モデルに渡るので、入力トークンはどこまで増えるのか。使うツールを質問ごとに絞る方法はあるのか

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に `server.tool()(tools.get_lecture_summary)` の1行を書き足し、get_lecture_summary を MCP のツールとして公開した（エージェント側の app/mcp_servers.json と app/mcp_agent.py は変更していない）
- 結果：`--list-tools` の一覧に glossary_get_lecture_summary が増えた。「第2回では何を学びますか？」の質問で `[tool call]   glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、`[tool return]` に「# 第2回 ファインチューニングとLoRA」が返った（モデル応答 2 回）。`uv run pytest -q` は 21 passed
- 気づき・疑問：エージェント側を何も変えていないのに、起動時にサーバーへツールの一覧を問い合わせるので、サーバーに 1 行足すだけでツールが使えるようになった。モデルは search_glossary ではなく get_lecture_summary を選び、「第2回」を引数 lecture=2（整数）に変換していた。説明文と型ヒントだけで、ツールを正しく使い分けている。疑問：逆に、サーバー側でツール名や引数を変えると、エージェント側には知らせがないまま動きが変わってしまう。自分で作ったサーバーでも、外部のサーバーと同じように版を固定したほうがよいのか
