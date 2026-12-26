# スプリント E（2026-12-18 開始）

スプリント D は、順 1〜6 のうち problem_list.v2（PR #108 / #109）を除く 5 本と検査 3 本を訳了した（PR #104〜#106、#110〜#114。校正は encounter.v1 が 2026-12-18 に済み、残りは順次）。本書は E 群 3 本の計画。用語の決定は glossary-ja.md、用語以外の決定は docs/decisions-ja.md が正本で、本書は着手順と段取りだけを書く。

## 目的

12 月公開の基本セット（バイタルサイン）のうち、体温・体重・血圧（差分翻訳済み）と身長・BMI（スプリント D）に続く残り 3 本を日本語化する。3 本とも CKM に ja は無く、全文を新規に訳す。

## 対象と着手順

CKM の版は 2026-12-18 に再取得（`scripts/fetch_ckm.sh E`）。2026-09-09 の取得から版の変更なし。

| 順 | Issue | Archetype | CKM 状態 | codes | 原文の分量 | 備考 |
|---|---|---|---|---|---|---|
| 1 | #117 | openEHR-EHR-OBSERVATION.respiration.v2 | published 2.0.12 | 31 | 約 4.1k 字（74 行） | 呼吸。3 本に共通する状態の語（体位、労作、吸入酸素、交絡因子）を先に決められる |
| 2 | #118 | openEHR-EHR-OBSERVATION.pulse_oximetry.v1 | published 1.1.6 | 24 | 約 4.3k 字（59 行） | パルスオキシメトリ。#117 の「吸入酸素」「労作」を引き継ぐ |
| 3 | #116 | openEHR-EHR-OBSERVATION.pulse.v2 | published 2.0.9 | 50 | 約 7.3k 字（112 行） | 脈拍/心拍。最大。測定部位の値セット（左右の動脈）が多い。デモの heart_rate-pulse.v1（旧）を置換 |

1 日 1 本以上のペースで進める（2026-12-18、小林の方針）。3 本とも 1 archetype = 1 PR。

## 進め方

スプリント D と同じ（docs/sprint-D.md「進め方」）。校正はまとめて行い、迷った訳語は要確認で残して先へ進む。PR は直前の PR の上に積む（base は main）。

## 用語の事前決定

用語集にある行はそれに従い、無いものは下の候補をそのまま採用して訳し、要確認として残す（スプリント D の検査 3 本と同じ扱い）。

| 英語 | 用語集 / 既訳 | 候補 / 論点 |
|---|---|---|
| Respiration（概念名） | 未登録 | 呼吸（targets の訳語案） |
| Pulse oximetry（概念名） | 未登録 | パルスオキシメトリ（targets の訳語案。他候補: 経皮的酸素飽和度測定） |
| Pulse/Heart beat（概念名） | 未登録 | 脈拍/心拍（targets の訳語案） |
| Rate | 未登録 | 呼吸数 / 脈拍数・心拍数。ノード名は「数」では不自然なので概念に応じて補うか要検討（他候補: 回数、レート） |
| Regularity / Regular / Irregular | 未登録 | 規則性 / 整 / 不整（他候補: 規則的 / 不規則） |
| Regularly Irregular / Irregularly Irregular | 未登録 | 規則的な不整 / 不規則な不整（他候補: 規則的不整脈 / 絶対性不整脈） |
| Rhythm / Character | 未登録 | リズム / 性状 |
| Depth: Normal / Shallow / Deep / Variable | 未登録 | 深さ：正常 / 浅い / 深い / 不定 |
| Presence / Present / Not detected | 未登録 | 有無 / あり / 検出されず（他候補: 触知せず） |
| Position / Body position: Lying / Sitting / Reclining / Standing/upright / Prone | 体位、立位、臥位（height.v2、blood_pressure.v2 の既存 ja） | 臥位 / 座位 / 半座位（リクライニング） / 立位 / 腹臥位 |
| Exertion | 未登録 | 労作（他候補: 運動負荷。blood_pressure.v2 の既存 ja を確認して合わせる） |
| Inspired oxygen | 未登録 | 吸入酸素（他候補: 吸入酸素濃度） |
| Confounding factors / Device / Comment / Any event | 交絡因子 / 機器 / コメント / 任意のイベント | 用語集どおり |
| Method: Palpation / Auscultation / Automatic, non-invasive / Automatic, invasive | 未登録 | 方法：触診 / 聴診 / 自動（非侵襲） / 自動（侵襲） |
| Body site / Sensor site | 測定部位（body_temperature.v2） | 測定部位 / センサー装着部位 |
| Radial / Carotid / Femoral / Brachial artery - Left / Right、Ear lobe | 未登録 | 橈骨動脈 / 頸動脈 / 大腿動脈 / 上腕動脈（左 / 右）、耳朶 |
| Clinical description / Clinical interpretation / Interpretation | 臨床的解釈（body_mass_index.v2、要確認） | 臨床的記述 / 臨床的解釈 / 解釈 |
| SpO₂ / SpOC / SpCO / SpMet / Waveform | 未登録 | 記号は英字のまま。Waveform＝波形 |
| Pre/post-ductal / Pre-ductal / Post-ductal / Indeterminate | 未登録 | 動脈管前・後 / 動脈管前 / 動脈管後 / 判定不能 |
| Multimedia image | マルチメディア表現（Multimedia representation） | マルチメディア画像 |

## 状態

- 訳了: respiration.v2（#117、2026-12-23、要確認 15 行は未校正）。
- 訳了: pulse_oximetry.v1（#118、2026-12-25、要確認 13 行は未校正）。
- 訳了: pulse.v2（#116、2026-12-26、要確認 18 行は未校正）。
- スプリント D の残り: problem_list.v2（PR #109、別セッション）、校正（report / report-result / height / body_mass_index / 検査 3 本）。
- 保留: family_history.v2（#43）、service_request.v1 の 1.1.3 差分（#51）。
