# スプリント C（2026-11-28 開始）

スプリント B は 2026-11-28 にクローズした（docs/sprint-B.md）。C 群の先頭の INSTRUCTION.medication_order.v3（#66）はスプリント B に前倒しして翻訳・CKM アップロード済みなので、本書は C 群の残り 4 本（#67〜#70）の計画。用語の決定は glossary-ja.md、用語以外の決定は docs/decisions-ja.md が正本で、本書は着手順と段取りだけを書く。

## 目的

jp_referral の「現在の処方」欄は、medication_order.v3 の最小構成 6 ノードで表している（decisions-ja.md、2026-09-25）。C 群の残りは、そこに構造化した薬剤情報と用法（用量・投与タイミング）を足すための CLUSTER 4 本で、いずれも medication_order.v3 の SLOT に入れ子で入る。

```
INSTRUCTION.medication_order.v3
├─ at0143 薬剤詳細（SLOT）                         ← CLUSTER.medication.v2
└─ at0177 構造化された用量・タイミングの指示（SLOT） ← CLUSTER.therapeutic_direction.v1
      └─ at0176 Dosage＝用法（SLOT）                ← CLUSTER.dosage.v2
            └─ at0037 Daily timing（SLOT）         ← CLUSTER.timing_daily.v1
```

## 対象と着手順

CKM の版は 2026-11-28 に再取得（`scripts/fetch_ckm.sh C`）。2026-09-09 の取得から版の変更なし。4 本とも ja はまだ無い。

| 順 | Issue | Archetype | CKM 状態 | codes | 原文の分量 | 備考 |
|---|---|---|---|---|---|---|
| 1 | #67 | openEHR-EHR-CLUSTER.medication.v2 | published 2.0.6 | 25 | 約 8.0k 字（68 行） | medication_order の「薬剤詳細」SLOT。剤形・含量・成分。C 群の残りで最大 |
| 2 | #68 | openEHR-EHR-CLUSTER.therapeutic_direction.v1 | published 1.4.2 | 12 | 約 3.2k 字（34 行） | medication_order の「構造化された用量・タイミングの指示」SLOT。dosage / timing を束ねる |
| 3 | #69 | openEHR-EHR-CLUSTER.dosage.v2 | published 2.0.3 | 9 | 約 3.9k 字（31 行） | #68 の Dosage SLOT。#68 の直後に |
| 4 | #70 | openEHR-EHR-CLUSTER.timing_daily.v1 | published 1.0.2 | 15 | 約 3.1k 字（45 行） | #69 の Daily timing SLOT。「1 日 3 回毎食後」などの用法 |
| 追加 | #96 | openEHR-EHR-OBSERVATION.progress_note.v1 | published 1.1.2 | 7 | 約 2.3k 字（13 行） | 経過記録。2026-11-29 に対象へ追加（targets #40）。処方系の 4 本とは独立なので、追加と同時に翻訳した |
| 追加 | #98 | openEHR-EHR-COMPOSITION.progress_note.v0 | DRAFT 0.0.1-alpha | 1 | 約 1.9k 字（5 行） | 経過記録の文書。2026-11-29 に対象へ追加（targets #41）。追加と同時に翻訳 |
| 追加 | #99 | openEHR-EHR-SECTION.soap.v0 | DRAFT 0.0.1-alpha | 5 | 約 1.4k 字（17 行） | SOAP 見出し。2026-11-29 に対象へ追加（targets #42）。追加と同時に翻訳 |

4 本とも小さいので、校正が追いつく範囲で続けて PR を出してよい（1 archetype = 1 PR は変えない）。

## 着手の前提

- **校正は後でまとめて行う（2026-11-29 決定）。** 当初は medication_order.v3 の校正（要確認 24 行）を先に済ませる予定だったが、細かい差異が出るたびに校正していてはきりがないので、4 本を先に訳し切り、medication_order.v3 と合わせて 5 本をまとめて校正する。
- それまで 4 本は medication_order.v3 の現行の訳（薬剤詳細、用量、服用タイミング、含量、剤形、投与経路 など）と用語集に従う。訳し分けに迷った語、medication_order.v3 と揃っていない語は TSV の note 列に `要確認:` で残し、校正時に 5 本へ一括で波及させる。
- 校正で訳が変わったら、`uploaded` 済みの medication_order.v3 は CKM に再アップロードする。4 本の CKM アップロードも校正後にまとめて行う。

## 進め方（スプリント A・B・D で固まった手順）

1. `make new ADL=sprint/adl/<id>.adl` で `archetypes/<id>/{source,work}` を作る（status は `in_progress`）。
2. 翻訳は Claude Code が直接行う（Codex に依頼する場合は docs/codex-translate-prompt.md）。手本は docs/style-examples.md と校正済み archetype（同じ構文は同じ訳し方）。
3. 原文・用語集・規則と突き合わせて `make build` → `make check`。
4. PR（1 archetype = 1 PR、base は main、`Closes #N`）。要確認は TSV の note 列と PR 本文に。
5. 校正は `work/<id>.ja.tsv` を直接直して「校正終了」→ Claude Code が `make import` で取り込み、用語集を確定に更新（`review:` コミット）。
6. マージ後、人間が CKM にアップロードして `status.tsv` を `uploaded` に。status の変更は status 用ブランチの PR で main に入れる。複数まとめてよい。
7. 群をまたぐ前に用語集の更新をマージする。

## 用語の事前決定（着手前に決める）

用語集にある行はそれに従い、無いものは候補を挙げる（決まったら用語集の共通語表に追加）。

| 英語 | 用語集 | 候補 / 論点 |
|---|---|---|
| Medication details（medication.v2 概念名） | 薬剤詳細（medication_order at0143 の SLOT 名） | SLOT 名と同じ「薬剤詳細」（targets の訳語案どおり） |
| Form / Strength | 剤形 / 含量 | 用語集どおり。Strength (concentration) / Strength (presentation) は 含量（濃度）/ 含量（製剤単位）が候補。numerator / denominator は 分子 / 分母 |
| Ingredient / Constituent / Excipient / Adjuvant | excipients＝賦形剤（adverse_reaction_risk） | 成分 / 構成成分 / 賦形剤 / 補助剤（アジュバント）。Ingredient と Constituent の訳し分けが論点 |
| Combination product / Single- / Multi-ingredient product / Ad-hoc mixture | 未登録 | 配合剤 / 単一成分製剤 / 複数成分製剤 / 用時調製の混合物（extemporaneous＝用時調製） |
| Batch ID / Manufacturer / Expiry | 未登録 | ロット番号 / 製造業者 / 有効期限（Batch は「バッチ ID」も候補。国内の医薬品表示は「製造番号」） |
| Therapeutic direction（概念名） | 未登録 | 治療指示（targets の訳語案）。medication_order の directions は「用法」「指示」と訳しているので、「用法指示」も候補 |
| Direction sequence / Direction duration | 未登録 | 指示の順序 / 指示の期間 |
| Indefinite / Indefinite - not to be discontinued | indefinite?＝無期限？（service_request） | 無期限 / 無期限（中止不可） |
| Repetition timing / Number of administrations | Administrations completed＝完了した投与回数 | 反復のタイミング / 投与回数 |
| Daily timing（dosage.v2 の SLOT） | 未登録 | 日内の服用タイミング（Timing - daily＝服用タイミング（日内）に合わせる） |
| Review criterion | Order start criterion＝オーダー開始基準 | 見直し基準（他候補: 再評価基準） |
| Dosage（dosage.v2 概念名） / Dose | 用法 / 用量 | **2026-11-28 決定**: Dosage＝用法、Dose＝用量。therapeutic_direction の Dosage SLOT、dosage.v2 の Dosage sequence も「用法」。medication_order at0174 Dosage justification＝用量の根拠 は例外（用語集） |
| Administration rate / Administration duration / Dose formula | administration＝投与 | 投与速度 / 投与時間 / 用量計算式 |
| Alternate dose / Alternate amount | 未登録 | 代替用量 / 代替量（別の単位で表した同じ量。「換算用量」も候補） |
| Timing - daily（timing_daily.v1 概念名） | 服用タイミング（日内） | **2026-11-28 決定**: 服用タイミング。「投与タイミング」は薬を渡した時点とも読めるので使わない。medication_order.v3 の「投与タイミング」2 か所も置換済み |
| Frequency / Interval / Specific time / Specific event / Time offset | time interval＝時間間隔 | 頻度 / 間隔 / 特定の時刻 / 特定のイベント / 時間のずれ（「食後 30 分」の 30 分） |
| As required / 'As required' criterion | 頓用 | **2026-11-28 決定**: 頓用 / 頓用の基準（PRN と同じ） |
| Exact timing critical? | 未登録 | 厳密なタイミングが必須（ラベルに「?」は付けない。infectious_disease_summary at0047 の扱いに合わせる） |
| On / off cycle / On / Off / Repetitions | 未登録 | 投与・休薬サイクル / 投与期間 / 休薬期間 / 反復回数 |

## 状態

- 翻訳済み・校正待ち（`review`）: #67 medication.v2（2026-11-29、要確認 12 行）。
- 翻訳済み・校正待ち（`review`）: #68 therapeutic_direction.v1（2026-11-29、要確認 6 行）。
- 翻訳済み・校正待ち（`review`）: #96 progress_note.v1（2026-11-29、要確認 3 行）。
- 翻訳済み・校正待ち（`review`）: #98 COMPOSITION.progress_note.v0（2026-11-29、要確認 2 行）、#99 SECTION.soap.v0（2026-11-29、要確認 5 行）。どちらも v0（DRAFT）なので、CKM へ上げるかは校正時に判断する。
- 翻訳済み・校正待ち（`review`）: #69 dosage.v2（2026-11-29、要確認 6 行）。
- 翻訳済み・校正待ち（`review`）: #70 timing_daily.v1（2026-11-29、要確認 7 行）。
- C 群は 7 本（処方系 4 本＋追加 3 本）とも翻訳済み。次は medication_order.v3 と合わせた一括校正。
- 校正待ち: medication_order.v3（要確認 24 行）。C 群の 4 本と合わせてまとめて校正する。
- 並行: スプリント D（docs/sprint-D.md、#78〜#86）は 9 本とも未着手。C の 4 本を訳し終えてから着手する。
- 保留: family_history.v2（#43）、service_request.v1 の 1.1.3 差分（#51。2026-11-28 時点で CKM は REASSESS_DRAFT、trunk は 1.1.3-alpha、最新公開版は 1.1.2 のまま）。
