# 第6回 解答

## 演習

- STEP 1 のツールの名前：
  - 関数を直接登録する方式：`search_materials`
  - MCPサーバーを経由する方式：`glossary_search_glossary`

- STEP 2 の [tool call]：
  ```
  [tool call] glossary_search_glossary({'query': '3レベル'})
  ```
  用語集から宿題の3レベル（基礎・実装・発展）に関する情報を取得し、回答が生成された。
  入力715トークン、出力148トークン、モデル応答2回。

- STEP 3 の [tool call]：
  ```
  [tool call] fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  ```
  fetchサーバーを追加し、ツール数が1個から2個に増加した。robots.txtの確認、HTTP 307によるリダイレクト、HTTP 200による本文取得を経て、MCP公式サイトの内容が日本語で要約された。
  入力2,230トークン、出力113トークン、モデル応答2回。

- STEP 4 の [tool call]：
  ```
  [tool call] aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  [tool call] aws_aws___search_documentation({'search_phrase': 'What is versioning in Amazon S3', 'topics': ['general']})
  ```
  AWS Knowledge MCPサーバーへの接続に成功し、ツール数が2個から7個に増加した。日本語及び英語による2回の検索が行われ、Amazon S3のバージョニングに関する回答が生成された。
  入力11,339トークン、出力142トークン、モデル応答3回。

- 気づき・疑問：
  自作サーバーの起動、公開サーバーの取得・起動、外部サーバーへのURL接続という3種類の接続方式を実際に検証した。接続方式が異なっても、モデルにはツール名・説明文・引数が共通の形式で提供されることを確認した。また、AWSの検索では、日本語による検索に続いて英語による追加検索が行われたことが興味深かった。ツールの増加は機能の拡張につながる一方、ツールの説明文や検索結果による入力トークン数の増加、外部への情報送信、接続先の信頼性及び権限制御についても考慮する必要がある。

## 宿題

- 取り組んだレベル：基礎（Basic）

- やったこと：
  `app/mcp_server.py` のTODOコメントの直下に、以下の1行を追加した。
  ```python
  server.tool()(tools.get_lecture_summary)
  ```
  `git status` 及び `git diff` により変更内容を確認した。演習時点からエージェント側のコード及び接続設定を変更することなく、ツール一覧の表示、実際の質問による呼び出し、pytestによるテストを実施した。

- 結果：
  モデルに見えているツール数が7個から8個に増加し、`glossary_get_lecture_summary` が追加されたことを確認した。

  「第2回では何を学びますか？」という質問に対して、以下のツール呼び出しが行われた。
  ```
  [tool call] glossary_get_lecture_summary({'lecture': 2})
  ```
  第2回の講義要旨が取得され、ファインチューニング、SFT、PEFT、LoRA等に関する回答が生成された。

  使用モデル：gemini-3.5-flash-lite
  入力5,942トークン、出力211トークン、モデル応答2回。

  `uv run pytest -q` の実行結果：
  ```
  21 passed in 5.40s
  ```
  全21件のテストが成功した。

- 気づき・疑問：
  サーバー側に1行追加するだけで、エージェント側を変更せずに新しいツールが認識され、実際に利用できることを確認した。MCPによる機能の分離は、ツールの再利用性、拡張性及び保守性の向上に有効であると理解した。一方、サーバー側で公開する機能の変更がエージェント側の利用可能な機能にも反映されるため、ツールの公開範囲、アクセス権限、変更管理及び監査可能性を確保することが、AIエージェントのガバナンス上も重要であると考えた。
