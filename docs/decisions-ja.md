# 決定事項（用語以外）— 正本

用語の決定は `glossary-ja.md` が正本。ここには翻訳者情報・運用方針・ローカライズ方針・CKM への提案状況など、用語以外の決定を置く。エージェントは作業開始時に本ファイルを読む。決定が変わったら本ファイルを同じ PR で更新する。

## 翻訳者情報（2026-09-11 統一）

- `translations["ja"]` の author は **Shinji KOBAYASHI / NPO openEHR Japan / skoba@moss.gr.jp** で統一する（Makefile の `AUTHOR` / `ORG` / `EMAIL` 既定値）。
- 旧表記（Shinji Kobayashi / Gifu University / shnj.kobayashi@gmail.com）で build 済みの `upload/<id>.adl` は再 build して翻訳者ブロックを更新する。訳文は変えない（build 前後の diff が翻訳者ブロックのみであることを確認する）。
- CKM にアップロード済みのもの（`status.tsv` が `uploaded`）は、翻訳者ブロックを直した ADL を再アップロードする。再アップロード対象は PR 本文に列挙する。
- CKM 上の既存 ja 訳（OBSERVATION.blood_pressure.v2 / body_weight.v2 / body_temperature.v2）は元から NPO openEHR Japan / skoba@moss.gr.jp 名義。`inject --merge` は翻訳者ブロックに触らない。

## 対象と優先順位

- 対象は `sprint/targets.tsv`（A〜E 群 35 本＋差分 3 本。#37 CLUSTER.symptom_sign.v2 は story.v1 の直後に着手）。対象外を訳すときは先に Issue と targets.tsv への追加 PR。
- 大物（medication_order / symptom_sign / laboratory_test_result / problem_diagnosis / adverse_reaction_risk / family_history / specimen / problem_qualifier）は必ず 1 本ずつ。群をまたぐ前に用語集の更新をマージする。
- EVALUATION.family_history.v2（2.0.5-alpha、審査中）は、alpha 版への翻訳の扱いについて CKM 側（Discourse）の回答が出るまで着手しない。
- INSTRUCTION.service_request.v1 は 1.1.3 公開後に差分翻訳する（2026-09-20 時点で未公開、REASSESS_DRAFT 1.1.2）。 2026-09-20 に 1.1.2 ベースの訳を CKM にアップロードしようとしたところ、current branch が審査中の次版で at0144/45/47 削除・at0154〜58 追加・use 全面改訂の警告が出たため Commit せず中止。公開後に `make update`（Issue #51）で版上げして再訳する。
- スプリント B（2026-09-20〜）の着手順は docs/sprint-B.md。差分翻訳 3 本 → social_summary → adverse_reaction_risk → anatomical_location（#38、Issue #59）→ adverse_reaction_event → medication_order（#17、Issue #66。C 群から前倒し）→ infectious_disease_summary（v0）。family_history.v2 は保留のまま。
- スプリント C（2026-11-28〜）の着手順は docs/sprint-C.md。medication.v2（#67）→ therapeutic_direction.v1（#68）→ dosage.v2（#69）→ timing_daily.v1（#70）。校正は 4 本を訳し切ってから medication_order.v3（要確認 24 行）と合わせてまとめて行う（2026-11-29 決定。細かい差異のたびに校正しない）。
- スプリント D（2026-10-13〜）の着手順は docs/sprint-D.md。11 月の JAMI チュートリアルのデモ帳票向けに、encounter → problem_list → report → report-result → height → body_mass_index → laboratory_test_result → laboratory_test_analyte → specimen（Issue #78〜#86）。検査 3 本は用語の事前決定を済ませてから。
- スプリント E（2026-12-18〜）の着手順は docs/sprint-E.md。12 月公開の基本セット向けに、respiration → pulse_oximetry → pulse（Issue #116〜#118）。用語の事前決定は sprint-E.md の候補をそのまま採用し、要確認で残す。
- jp_referral の「現在の処方」は INSTRUCTION.medication_order.v3 を最小構成（Medication item、Overall directions description、Specific directions description、Order start date/time、Clinical indication、Comment の 6 ノード）で使う。構造化用法（#18〜#21）は後から任意ノードとして足す（2026-09-25）。

## status.tsv と CKM の審査状態

- CKM は翻訳入り ADL のアップロードを受け付ける（元と同じファイル名 `<id>.adl` が必須）。build_uid / revision は CKM が管理する。
- `status.tsv` は CKM の審査状態を自動では追わない。セッション開始時に `make status` を実行し、`uploaded` が残っていれば CKM で accepted になったかを人間に確認するよう促す。accepted なら `make set-status ID=<id> STATE=accepted CKM_URL=<url>` と Issue クローズを提案する（状態を付けるのは人間）。

## ローカライズ方針（2026-09-11）

- Demographics 系（CLUSTER.address.v1 / CLUSTER.person.v1 / CLUSTER.structured_name.v1 / CLUSTER.organisation.v1）は翻訳だけでは完結しない。住所の表記規則、氏名・住所・医療機関名のふりがな（表記種別）は、**NPO openEHR Japan で使う分はローカライズで対応する**。国際版への変更要求（CR）は並行して出すが、採否・時期は読めないので待たない。
- 国際アーキタイプの特殊化（ADL の `<概念名>-<特殊化名>` 記法。旧 MML の `-japan` はこれ）は作らない。新しいデータ要素が要るときは、既存スロット（address.v1 の Structured address、person.v1 / organisation.v1 の Additional details）に挿す新規 CLUSTER（概念名＋`_jp`）か、CKM への CR で解決する。
- 翻訳層でできるのは、comment に日本の対応物を例示すること（「例：都道府県」「例：市区町村」）まで。原文の意味は変えない。
- 詳細は `docs/localisation-ja.md`。

## CKM への提案（CR）

- structured_name.v1 への Representation（表記種別：ideographic / syllabic / alphabetic、phonetic は議論用）追加と、organisation.v1 の代替名称。文案は `docs/cr-name-representation.md`。状態：提出済み（CR 1013.36.1512：https://ckm.openehr.org/ckm/archetypes/1013.1.5359/changerequests/1013.36.1512 。editor の回答待ち）。

## 経緯の記録

- 2026-09-06：紹介状群（request / reason_for_encounter / referral_details / service_request）から着手。用語集の起点。
- 2026-09-09：スプリント化。リポジトリ作成。翻訳スプリントの優先リスト（34 本＋差分 3 本）。
- 2026-09-10：problem_diagnosis.v1 を CKM へアップロード。ディレクトリ構成を段階別に改訂。
- 2026-09-11：problem_qualifier.v2 を CKM へアップロード。story.v1（病歴）校正。symptom_sign.v2 を A 群に追加。`inject --merge` 追加。翻訳者情報を NPO 名義に統一。ローカライズ方針決定。
- 2026-09-19〜20：A 群の残り（person / structured_name / address / electronic_communication / organisation / media_file）を Codex 翻訳＋校正。翻訳済み 16 本を現行規則で再レビューし全本校正（PR #39）。校正で clinician＝医療従事者、transfer of care＝診療の引き継ぎ、Structured name＝構造化された人名、Occurrence＝発症区分、Resolving factor＝消失因子、ad hoc の定型を決定。スプリント B の Issue #41〜#48 を作成。
- 2026-09-21：CLUSTER.anatomical_location.v1（1.5.1）を対象 #38 として追加（Issue #59。adverse_reaction_risk の後、adverse_reaction_event の前に着手）。structured_name.v1 の Representation CR を CKM に提出（1013.36.1512、editor の回答待ち）。
- 2026-09-25：INSTRUCTION.medication_order.v3（3.2.1、57 コード）を C 群から前倒し（Issue #66。adverse_reaction_event の後）。C 群の Issue #66〜#70 を作成。jp_referral「現在の処方」は medication_order の最小構成 6 ノードで表す（JP-CLINS 430 JP_MedicationRequest_eCS 対応）。intolerance＝不耐症に決定（adverse_reaction_risk #65）。
- 2026-10-13：スプリント B 完了（adverse_reaction_risk / adverse_reaction_event / anatomical_location / social_summary / 差分翻訳 3 本を CKM へアップロード。infectious_disease_summary.v0 は PR #77 で校正待ち、medication_order.v3 は PR #72 で校正待ち）。スプリント D 開始（docs/sprint-D.md、Issue #78〜#86）。D 群 9 本の CKM 版を再取得、変更なし。
- 2026-11-28：DEMOGRAPHIC-PARTY_IDENTITY.person_name.v0（0.0.1-alpha、Issue #88、対象 #39）を翻訳・校正し CKM へアップロード（1013.1.477、CKM 上の状態は REVIEWSUSPENDED）。アップロード時、CKM では他の編集者が編集中の表示だったが、チェックアウトしてアップロードした。相手の編集がコミットされると ja が欠けたり未訳コードが増えたりする可能性があるので、改版に気づいたら CKM から ADL を取り直して `make new` → `make build` で差分を確認する。同日、INSTRUCTION.medication_order.v3（3.2.1）も CKM へアップロード（1013.1.5946）。
- 2026-11-28：EVALUATION.infectious_disease_summary.v0（DRAFT 0.0.1-alpha、Issue #45）を CKM へアップロード（1013.1.1918）。「CKM へ上げるかは別途判断」（docs/sprint-B.md）としていたが、CKM での最終コミットが 2019 年で改版リスクは低いと判断した。work/*.ja.tsv の要確認 7 行は未校正のままアップロードしており、校正で訳を変えた場合は再アップロードが必要。
- 2026-11-28：スプリント B をクローズ（保留の family_history.v2 を除く 9 本を CKM へアップロード済み。状態の一覧と残作業は docs/sprint-B.md）。同日 CKM の REST API で照合し、clinical_synopsis.v1（1.0.6）、symptom_sign.v2（2.1.5）、body_temperature.v2（2.1.11）、body_weight.v2（2.1.13-alpha）、blood_pressure.v2（2.0.17-alpha）、social_summary.v1（1.1.2-alpha）にこちらの ja が入っていることを確認。request.v1（1.1.4）の ja は 2026-09-20 の校正より前の訳のまま。それ以外の `uploaded` は ja 未反映。こちらの ja が入っていた 6 本は、小林の指示で同日 `accepted` にした（request.v1 は `uploaded` のまま）。
- 2026-11-28：スプリント C 開始（docs/sprint-C.md、Issue #67〜#70）。C 群 5 本の CKM 版を再取得、変更なし。INSTRUCTION.service_request.v1 は同日時点でも 1.1.3 未公開（REASSESS_DRAFT、trunk 1.1.3-alpha、最新公開版 1.1.2、最終更新 2026-07-15）で保留のまま。COMPOSITION.request.v1 は 1.1.4 が公開済みで編集中ではない。
- 2026-11-29：スプリント C の進め方を変更。medication_order.v3 の校正を待たずに #67〜#70 を続けて訳し、校正と CKM アップロードは 5 本まとめて後で行う（小林の指示。細かい差異が出るたびに校正しているときりがないため）。同日 CLUSTER.medication.v2（2.0.6、Issue #67）を翻訳。
- 2026-11-29：OBSERVATION.progress_note.v1（1.1.2、7 コード）を対象 #40 として追加（Issue #96、小林の指示）。D 群より早く進んでいるスプリント C に含め、同日翻訳。
- 2026-11-29：COMPOSITION.progress_note.v0 と SECTION.soap.v0（どちらも DRAFT 0.0.1-alpha）を対象 #41 / #42 として追加（Issue #98 / #99、小林の指示）。スプリント C に含め、同日翻訳。v0 のため改版時は `make new` し直す。
- 2026-12-05：スプリント D は検査 3 本（#78 → #79 → #80）から着手（小林の指示。docs/sprint-D.md の順 1〜6 は後に回す）。「用語の事前決定」は sprint-D.md の候補をそのまま採用して訳し、要確認として残す（校正はまとめて後で行う）。同日、検査 3 本の CKM 版を再取得（laboratory_test_result 1.2.8 / laboratory_test_analyte 1.2.3 / specimen 1.1.3、変更なし）し、OBSERVATION.laboratory_test_result.v1 を翻訳。
- 2026-12-05：CLUSTER.laboratory_test_analyte.v1（1.2.3）を翻訳。term の `hl7v2_mapping` / `fhir_mapping` は訳さず原文どおり ja に写す（`source` と同じ扱い。CKM 上の他言語も原文のまま）。tools/adl_i18n.rb の TERM_FIELDS と tools/scaffold_fill.rb の PREFILL に追加した。
- 2026-12-05：CLUSTER.specimen.v1（1.1.3）を翻訳。スプリント D の検査 3 本（#78 / #79 / #80、PR #104〜）は訳了。校正は 3 本まとめて行う。順 1〜6（encounter / problem_list / report / report-result / height / body_mass_index）は未着手。
- 2026-12-18：スプリント D の順 1〜6 に着手。COMPOSITION.encounter.v1（1.0.12、Issue #83）を翻訳。problem_list.v2（#84）は PR #109 があるので飛ばした。校正はスプリント D の残りを訳し切ってからまとめて行う。
- 2026-12-18：COMPOSITION.report.v1（1.3.1、Issue #82）を翻訳。
- 2026-12-18：COMPOSITION.report-result.v1（1.1.0、Issue #81）を翻訳。親 report.v1 から継承したノードは report.v1 と同じ訳にした（report.v1 の校正で訳を変えたら report-result.v1 にも波及させる）。
- 2026-12-18：OBSERVATION.height.v2（2.1.1、Issue #85）を翻訳。内部ノード名 history / Simple / List は英字のまま。
- 2026-12-18：OBSERVATION.body_mass_index.v2（2.1.0、Issue #86）を翻訳。スプリント D の順 1〜6 は、PR #108 / #109 がある problem_list.v2 を除いて訳了（PR #110〜#114、積み上げ）。校正はスプリント D の全 PR（#104〜#106、#108〜#114）をまとめて行う。
- 2026-12-18：COMPOSITION.encounter.v1 を校正（小林）。interaction＝対話（「やり取り」から変更）、face-to-face or remote interaction＝直接の対話でも、遠隔での対話でもよい、medication summary＝処方要約。ケア対象者・ケアイベントは難しいがそのままとする。要確認 4 行は確定。
- 2026-12-18：スプリント E 開始（docs/sprint-E.md、Issue #116〜#118）。E 群 3 本（pulse 2.0.9 / respiration 2.0.12 / pulse_oximetry 1.1.6）の CKM 版を再取得、変更なし。着手順は respiration → pulse_oximetry → pulse。今後は 1 日 1 本以上のペースで翻訳を進める（小林の方針）。
- 2026-12-23：COMPOSITION.report.v1 を校正（小林）。carry information＝情報を格納する、different aspects＝異なる観点、activities＝診療行為。要確認 6 行は確定。継承先の report-result.v1 に「格納する」「観点」を波及（report-result 固有の要確認 4 行は未校正のまま）。
- 2026-12-23：COMPOSITION.report-result.v1 を校正（小林）。time-related imaging examination test results＝特定の時点に関連した 1 件以上の画像検査の結果。原文の誤記 COMPOSITION.encouter は訳文では COMPOSITION.encounter に直した。要確認 4 行は確定。
- 2026-12-23：OBSERVATION.respiration.v2（2.0.12、Issue #117）を翻訳（スプリント E の順 1）。用語の事前決定は sprint-E.md の候補を採用したが、Regular / Irregular は呼吸の文脈に合わせて「規則的 / 不規則」、Lying は description（on their back）に合わせて「仰臥位」とした（要確認）。小林の校正中は並行作業をしない（校正を取り込んでから次の翻訳に着手する）。
- 2026-12-25：OBSERVATION.pulse_oximetry.v1（1.1.6、Issue #118）を翻訳（スプリント E の順 2）。用語の事前決定は sprint-E.md の候補を採用し、吸入酸素・労作は respiration.v2 に合わせた（要確認）。
- 2026-12-26：OBSERVATION.pulse.v2（2.0.9、Issue #116）を翻訳（スプリント E の順 3。E 群 3 本は訳了）。用語の事前決定は sprint-E.md の候補を採用した。Regular / Irregular は脈拍の慣用に合わせて「整 / 不整」とし、respiration.v2 の「規則的 / 不規則」とは揃えていない（要確認）。
