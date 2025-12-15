# 全体アーキテクチャ（前提）

データ（PDF→チャンク）

各チャンクに最低限このメタデータを持たせます（重要）：

page

section_path（見出し階層）

topic_tag：copper | fiber | complaint | switch | process

artifact_tag：safety | test_sequence | checklist | how_to | caution

phase_hint：identify | locate | analyze | action | verify | document（自動付与でOK）

sequence_key：(page, heading_index, paragraph_index)（並べ替え用）

logical orderはLLMに推論させず、sequence_keyでページ順・見出し順に並べます。

検索（Hybrid）

BM25（全文） + Vector（意味）

topK（例30）→ rerank → topN（例8〜12）

返却の基本契約（UI）

「ケース（case）」単位のマルチターン。

POST /cases：最初の入力（アラーム/ログ/観測）

POST /cases/{id}/observations：テスト結果入力

GET /cases/{id}：現在の推奨手順/状態

段階1：Identify & Plan tests（＝Locateのための手順提示）
入力（UI）

incident_text（自然文）

任意：known_context（site/device/port/vlanなど）

RAG処理
1) ルーティング用の軽量クエリ（短く）

目的：どの章を主に引くか（copper/fiber/complaint/switch）を当てる

routing_query（例）

入力キーワードそのまま + 同義語少し

例："autotest fail permanent link cat6a"

例："otdr attenuation polarity vfl"

例："can't connect dropped connection poor performance ping traceroute"

2) Safety専用クエリ（必ず別で引く）

目的：required safety checksを“埋もれさせない”

safety_query（例）

fiber safety never look into fiber dust covers visible light paper

tester calibration ambient temperature battery reference set

backup configuration rollback second terminal session

3) Test sequence専用クエリ（必ず別で引く）

目的：logical test sequenceを抽出する材料を集める

test_sequence_query（例）

copper：wiremap length insertion loss tdr tdx advanced diagnostics

fiber：polarity length attenuation olts otdr vfl end-face cleaning

complaint：can't connect collision domain broadcast domain ping traceroute

switch：snmp port utilization errors broadcast storm vlan forwarding table

LLM処理（1回）

役割：抽出＋整形（創作禁止）
入力：incident_text + 取得チャンク（safety/test-seq/main）

出力（JSON）：

issue_summary（短い要約）

routing（domain/media）

required_safety_checks（引用ページ付き）

logical_test_sequence（番号付き、各テストの目的・次に入力してほしい値を明記）

test_result_form_schema（UIがそのままフォーム生成できる定義）

missing_info_questions（不足情報がある場合だけ）

test_result_form_schema の例

copperの場合：

wiremap: pass/fail, fault_type

length_m

autotest: pass/fail, marginal(*)

tdr/tdx: event_distance_m, notes

fiberの場合：

polarity_swap_test_result

attenuation_db, reference_ok

otdr_event_distance_m

end_face_inspected: yes/no

ここが「Locatingは分けないといけない」の解決策です。
Locateは“テスト計画＋結果入力フォーム生成”で完結させて、実行は人間。

UI返却

Safetyカード（最上段）

Test sequence（番号付き）

結果入力フォーム（schemaから自動生成）

状態：WAITING_FOR_TEST_RESULTS

段階2：Analyze & Action（テスト結果の解釈→対処提示）
入力（UI）

case_id

observations（段階1フォームで受け取った値）

任意：追加ログ/画像/測定メモ

RAG処理
1) 観測結果を含めた再検索（症状→原因候補を絞る）

analysis_query：

例："wiremap split pair", "crc errors duplex mismatch", "attenuation test failure reference set"

2) Action候補の検索（対処に直結する段落を拾う）

action_query：

交換、再終端、清掃、設定変更、ポート変更、バックアウト等のキーワード

（switchなら）“変更前バックアップ/ロールバック”もここで必ず拾う

3) Action safety（変更安全性）専用検索（推奨）

action_safety_query：

backup configuration document actions rollback second terminal session

LLM処理（1回）

役割：根拠から「言える範囲」の原因仮説と、最短復旧のアクションを組む

出力（JSON）：

analysis：原因候補（優先順位）＋根拠（ページ）

action_plan：最短復旧（手順）＋注意点（変更安全性）

if_needed_next_tests：確度が足りない場合の追加テスト（→Locateに戻す）

action_safety_checks：バックアップ/ロールバック/影響範囲確認（引用付き）

UI返却

分析（候補原因）

対処案（チェックリスト＋コマンド欄は空でOK）

追加テストが必要なら「Locateに戻る」ボタン

状態：ACTION_PROPOSED または NEED_MORE_TESTS

段階3：Verify（再発・二次障害がないか確認）
入力（UI）

action_taken（どれを実施したか）

post_action_observations（再テスト結果）

RAG処理

verify_query：

test to verify resolved checkout procedure other normal operations

document results save test results model serial software version（docと一部重なる）

LLM処理（1回）

役割：検証手順の提示＋二次障害チェックの観点を返す

出力（JSON）：

verification_steps：再測定、ユーザ確認、簡易チェックアウト

secondary_issue_checks：関連操作を数個（ガイド準拠）

pass_fail_gate：OKならDocへ、NGならLocate/Analyzeへ戻す分岐

UI返却

Verifyチェックリスト（完了チェック可能）

OK/NG分岐

状態：VERIFIED or NOT_VERIFIED

段階4：Document & Feedback（チケットに貼れる形へ）
入力（UI）

ここまでの case 全履歴（入力→テスト→結果→対処→検証）

RAG処理

基本は「これまで引用したチャンク」を再利用（再検索は不要でもOK）

ただし supplier連絡や記録項目がある章（例：copperでテスター型番/ソフトver保存）を補完検索しても良い

LLM処理（1回）

役割：テンプレに埋めてレポート生成（引用ページ付き）

出力：

incident_report_markdown

user_feedback_text（再発防止の一言）

attachments_suggestion（保存すべき測定結果など）

UI返却

Markdown（コピー可能）

“保存”ボタン（DB/ファイルに格納）

重要：5フェーズは「状態」と「見せ方」に残す

あなたの4段階の中で、UI表示はこう整理すると要件と完全一致します：

段階1：Identification + Localization(Plan) + Safety + Logical test sequence

段階2：Analysis + Action（＋Action safety）

段階3：Verification

段階4：Documentation & Feedback

つまり 要件のフェーズは出力セクションとして保持しつつ、実行はマルチターンで分割。

実装の最短Tips（壊れにくくする）

LLMには常に「根拠チャンクのみ参照」「不明は unknown」「ページ必須」を課す

safety と test_sequence は 別クエリで必ず拾う（漏れ防止）

並び順は sequence_key 固定（logical sequenceをLLMに任せない）

“追加テストが必要”を返せるようにして、Locateへループ可能にする