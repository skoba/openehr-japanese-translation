# openEHR アーキタイプ日本語翻訳 用語集・スタイルガイド

紹介状（referral）関連アーキタイプ群の翻訳で訳語を揃えるための基準。
新しい訳語が確定するたびに追記する。1本目 openEHR-EHR-COMPOSITION.request.v1 で確定した内容を起点とする。
2026-09-06 小林先生の改訂（ケア対象者・医療従事者・臨床検査・薬剤監査・Extension 非翻訳、encounter＝診察／contact＝受診）を反映済み。

## 文体規則

- `text`（ノード名）は名詞句。句点なし。画面ラベルに使われる前提で簡潔に。
- `description` / `comment` / `purpose` / `use` / `misuse` は「〜。」で終える常体（である調）。
- 原文の段落・箇条書き（`- `）・空行はそのまま保つ。箇条書きの各項目は「。」で終え、原文末尾の `;` / `; or` / `; and` は「；」「；または」「；および」として残さない（organisation.v1 校正 2026-09-19 で改訂。旧規則は「；」「および」を行内に残していた）。
- アーキタイプ名（`COMPOSITION.encounter` など）、RM クラス名、`FHIR`/`CIMI` 等の固有名は英字のまま。 「archetype」という語自体も英字のまま書き、「アーキタイプ」とは訳さない（2026-09-10 校正で統一）。
- `@ internal @` は訳さない。内部ノード名 `Tree` / `List` / `History` 等も他言語版（de/sv/nb/nl）に倣い英字のまま残す。
- CLUSTER スロット `Extension` も訳さず英字のまま（description / comment は訳す）。
- `copyright` は原文どおり（`© openEHR Foundation`）。
- `keywords` は原文の語に加え、CKM で日本語検索されそうな語を少数追加してよい（例：「紹介状」）。
- 括弧は全角「（）」、区切りは読点「、」。英数字は半角。

### こなれた訳のための規則（2026-09-19、校正の傾向から）

原文の構文をなぞらず、日本語の医療文書として自然に読めることを優先する。校正済み archetype（person.v1、electronic_communication.v1、organisation.v1、problem_diagnosis.v1、problem_qualifier.v2、symptom_sign.v2、story.v1、clinical_synopsis.v1、adhoc.v1）の `work/fill.rb` と docs/style-examples.md を訳の手本とし、同じ構文は同じ訳し方をする。

1. 関係節が二重三重になる文は二文に分ける（一文 60 字程度を目安）。英文の一文を一文に対応させる必要はない。
2. 「〜についての詳細」→「〜に関する詳細情報」。「〜の特定」「〜の記述」のような名詞化は、可能なら動詞に戻す（例：identification of X →「X を示す」「X を特定する」）。
3. as (they are) known or understood in the course of clinical documentation →「臨床記録の作成に際して取得した」（定型）。
4. Not to be used to record X - use Y for this purpose →「X の記録には、本archetypeではなく Y を用いる」。「〜ために用いてはならない。その目的には〜を用いること」を機械的に繰り返さない。
5. 箇条書きの各項目は名詞句で止めず、「〜を用いて、〜を記録する。」のように動詞で終える。
6. description / comment 内の the individual / a person は「個人」、健康記録の対象者本人は「本人」。「その人」は使わない。
7. 「〜であって」「〜でありうる」「〜されうる」のような英文直訳の接続・助動詞は、「〜であり」「〜こともある」「〜できる」に言い換える。
8. often ad hoc or when it is not appropriate or possible to … →「正式な登録簿や公式の一覧によらずに知り得た情報をその場で記録する場合や、…の利用が適切でない、または利用できない場合を主に想定している」（校正 2026-09-20。ad hoc は「公式の出所によらず、診療のその場で知り得た情報を記録する」こと。「必要に応じて」「その都度」「臨時に」「一時的に」は使わない）。

## 共通語（RM・アーキタイプ横断）

| English | 日本語 | 備考 |
|---|---|---|
| subject of care | ケア対象者 | 「患者」と限定しない |
| healthcare provider | 医療従事者 | 個人・組織の両方を含む |
| organisation | 医療機関 / 組織 / 部門 | 医療文脈では「医療機関」 |
| encounter | 診察 | contact と区別する |
| contact (healthcare contact) | 受診 | encounter と区別する |
| encounter or contact | 診察または受診 | reason_for_encounter |
| transfer of care | 診療の引き継ぎ | 2026-09-20 に「移管」から変更（臨床現場の慣用）。transfer summary＝引き継ぎサマリー（request.v1 校正 2026-09-20）。handover も引き継ぎ |
| handover of care and clinical responsibility | 診療および臨床的責任の引き継ぎ | |
| request | 依頼 | 「要求」は使わない |
| service | サービス | |
| referral | 紹介 | 文書は「紹介状」 |
| consultation | コンサルテーション | |
| second opinion | セカンドオピニオン | |
| management advice | 診療方針に関する助言 | |
| diagnostic test | 臨床検査 | |
| home care from visiting nurses | 訪問看護師による在宅ケア | |
| rehabilitation facility | リハビリテーション施設 | |
| aged care assessment | 高齢者ケアのアセスメント | 「要介護認定」とは読み替えない（校正済み 2026-09-20） |
| medication review | 薬剤監査 | |
| physiotherapy / occupational therapy | 理学療法 / 作業療法 | |
| targeted / untargeted (request) | 宛先指定あり / 宛先指定なし | |
| Extension | Extension | 訳さない |
| local context | ローカルな文脈 | |
| reference models/formalisms | 参照モデルや形式手法 | problem_diagnosis 校正版（at0071 Extension description）に合わせた（2026-09-11。request / service_request の Extension も 2026-09-20 再レビューで同文に統一、校正済み） |
| additional metadata | 追加メタデータ | |
| Tree | Tree | 訳さない |
| archetype | archetype | 英字のまま。「アーキタイプ」と書かない（problem_diagnosis 校正 2026-09-10 で統一。「本archetype」「CLUSTER archetype群」のように続ける） |
| reason for encounter | 受診理由 | 概念名のみ国内慣用を優先（encounter＝診察の例外） |
| contact type | 受診区分 | 管理上の区分（初診・再診・救急・予定入院など） |
| presenting problem | 受診時のプロブレム | 「主訴」は同義語としてテンプレートで使用可 |
| chief complaint | 主訴 | |
| administrative category | 管理上の区分 | |
| category | 区分 | 断りがなければ「区分」（校正 2026-09-11。「カテゴリ」は使わない） |
| health issues / symptoms / physical signs | 健康上の問題 / 症状 / 身体的徴候 | |
| paramedical staff | （文脈訳）救急救命士 | reason_for_encounter use の「意識のない患者に対応する」文脈での訳。一般語としての対応ではない。日本語の「パラメディカル」は医師以外の医療職全般を指すので、辞書的に「救急救命士」と置き換えない。別の文脈では「医師以外の医療スタッフ」「救急隊員」など文脈で決める（2026-09-20） |
| routine antenatal visit | 定期の妊婦健診 | |
| elective admission | 予定入院 | |
| pre-employment medical | 雇用時健康診断 | |
| annual medical check-up | 年1回の健康診断 | |
| coding with a terminology is desirable | 用語集によりコード化することが望ましい | comment の定型句 |
| in templates | テンプレートでは | |
| referral details | 紹介状の詳細情報 | SECTION 名。校正 2026-09-20 で「紹介状の詳細」→「紹介状の詳細情報」 |
| referral request (slot) | 紹介依頼 | INSTRUCTION.service_request スロット名 |
| Details (slot) | 詳細情報 | 臨床情報スロット（referral_details at0002）。校正 2026-09-20 で「詳細」→「詳細情報」。story.v1 の Detail スロットは別 |
| example framework for modelling ... within a template | テンプレート内で〜をモデル化するための枠組みの例 | SECTION 系の定型句 |
| nested within | 〜の中に入れ子にして | |
| clinician | 医療従事者 | 医師に限らず看護師など臨床職全般を指すため「臨床医」「臨床家」は使わない（2026-09-20 決定。story / symptom_sign / problem_diagnosis / problem_qualifier / reason_for_encounter の 13 か所を置換）。healthcare provider と同じ語になるが、原文でもほぼ同義 |
| clinician, organisation or agency | 医療従事者、医療機関、または事業者 | service_request（clinician＝医療従事者 に合わせる） |
| service request | サービス依頼 | INSTRUCTION 概念名 |
| order | オーダー | order identifier＝オーダー識別子、order detail＝オーダー詳細 |
| requester / receiver | 依頼者 / 受領者 | Placer/Filler Order Identifier は英字のまま |
| service due | サービス実施予定 | 日時以外のテキストも許容 |
| service period start / expiry | サービス期間の開始 / 終了 | |
| reason for request / reason description | 依頼理由 / 理由の説明 | |
| intent | 意図 | |
| urgency: emergency / urgent / routine | 緊急度：緊急 / 至急 / 通常 | 校正済み（2026-09-20、全 archetype 校正完了時に確定） |
| supplementary information | 補足情報 | Boolean。後送する情報 |
| supporting information | 参考資料 | 添付する電子文書・画像等 |
| patient requirements | 患者側からの要件 | service_request at0116。言語・移動手段など、患者側が提示し提供側が満たすべきもの。校正 2026-09-20 で「患者の必要事項」から変更（「患者側の要件」は患者に課される条件に読めるため不採用） |
| service name / service type | サービス名 / サービス種別 | |
| request status | 依頼状態 | |
| distribution list | 配布先リスト | |
| specific details | 詳細記録 | CLUSTER スロット。problem_diagnosis 校正（2026-09-10）で「具体的な詳細」から変更 |
| complex timing | 複雑なタイミング | CLUSTER.service_direction スロット |
| clinical indication | 臨床的適応 | |
| indefinite? | 無期限？ | Boolean。原文の疑問符を踏襲 |
| narrative description | 叙述的な説明 | |
| data element / data point | データエレメント / データ項目 | 校正（2026-09-11）で「データ要素」→「データエレメント」に統一 |
| coding with a coding system is desirable, if available | 利用可能であれば、コード体系によりコード化することが望ましい | comment の定型句（terminology 版と区別） |
| allows multiple occurrences | 複数回の出現を許容する | comment の定型句 |
| follow-up appointment | フォローアップ受診 | |
| problem / diagnosis / condition | プロブレム / 診断 / 病態 | 訳し分ける。日本でのPOMRの文脈ではProblemは問題や課題と翻訳されることもあるが、主にプロブレムとされることが多い。ここでもそれを踏襲する。problem_diagnosis |
| health problem | 健康上のプロブレム | problem＝プロブレムに合わせる（problem_diagnosis 校正 2026-09-10。「health issues」は引き続き「健康上の問題」） |
| healthcare professional | 医療従事者 | healthcare provider と同じ訳（校正済み 2026-09-20） |
| carer | 介護者 | |
| wellbeing / well-being | ウェルビーイング | OK |
| injury / disability | 外傷 / 障害 | |
| Problem List | プロブレムリスト | COMPOSITION.problem_list |
| persistent and managed list / record a persistent and managed list | 永続的に管理する一覧 / 一覧として管理し、永続的に記録する | COMPOSITION.problem_list.v2 at0000 / purpose・use、SECTION.problem_list.v0 use。校正 2026-12-25 で確定（旧: 継続して管理する一覧）。record を伴う文は record まで含めて動詞句で訳す。use 末段の managed as a persistent list は「一覧として永続的に管理する」 |
| diagnoses identified / problems experienced by the subject | 判明した診断 / 対象者が抱えたプロブレム | COMPOSITION.problem_list.v2 purpose / use。校正 2026-12-25 で確定（旧: 特定された診断 / 対象者が経験したプロブレム） |
| specialist surgeon | 外科専門医 | problem_list.v2 / problem_list.v0 use。校正 2026-12-25 で確定（旧: 専門の外科医） |
| absence of any information (about the medical history) | 情報の欠落 | COMPOSITION.problem_list.v2 use。校正 2026-12-25 で確定 |
| Event / Persistent COMPOSITION | イベント型 / 永続型の COMPOSITION | COMPOSITION.problem_list.v2 use。要確認（他候補: 事象型 / 持続型） |
| versioning / audit trail | 版管理 / 監査証跡 | COMPOSITION.problem_list.v2 use |
| medical history (data) | 既往歴 | COMPOSITION.problem_list.v2 use |
| Discharge Summary | 退院時サマリー | |
| clinical consultation | 診察 | 紹介の consultation（コンサルテーション）とは区別 |
| clinical decision support | 臨床意思決定支援 | |
| Problem Oriented Medical Record | プロブレム志向型診療記録 | Larry Weed は英字のまま |
| problem/diagnosis name | プロブレム・診断の名称 | 概念名「プロブレム・診断」に合わせ区切りは「・」（problem_diagnosis 校正 2026-09-10）。校正済み 2026-09-20。校正前の用語集は「プロブレム/診断名」 |
| date/time clinically recognised | 臨床的に認識された日時 | problem_diagnosis 校正（2026-09-10）で「臨床的認識日時」から変更 |
| date/time of onset | 発症日時 | |
| date/time of resolution | 治癒した日時 | resolution or remission＝解消または寛解（校正済み 2026-09-20） |
| severity: mild / moderate / severe | 重症度：軽症 / 中等症 / 重症 | |
| body site / anatomical location | 身体部位 / 解剖学的部位 | 訳し分ける |
| structured body site | 構造化された身体部位表現 | CLUSTER スロット。problem_diagnosis 校正（2026-09-10）で採用 |
| status (qualifier slot) | 状態 | request status＝依頼状態 に合わせる（校正済み 2026-09-20） |
| clinical description / course description | 臨床的説明 / 経過記載 | problem_diagnosis 校正（2026-09-10）で「経過の説明」→「経過記載」 |
| diagnostic certainty: suspected / probable / confirmed | 診断確度：疑い / 推定 / 確定 | problem_diagnosis 校正（2026-09-10）で採用。校正前は「診断の確からしさ：疑い / ほぼ確実 / 確定」（指定難病の慣用訳） |
| cause / aetiology | 原因 / 病因 | |
| variant / subtype | 亜型 / サブタイプ | 校正済み（2026-09-20、全 archetype 校正完了時に確定） |
| impact | 影響 | |
| comment (element) | コメント | |
| last updated | 最終更新日 | |
| precoordinated code | 事前調整されたコード | SNOMED CT の pre-coordination |
| terminology / external terminology | 用語集 / 外部用語集 | |
| valueset | 値セット | |
| partial dates are acceptable | 部分的な日付も許容される | comment の定型句 |
| examination findings | 診察所見 | |
| laboratory test result | 臨床検査結果 | |
| imaging examination / imaging diagnosis | 画像検査 / 画像診断 | |
| pathological diagnosis | 病理診断 | |
| procedure | 処置 | |
| differential diagnosis | 鑑別診断 | |
| presenting complaint | 主訴 | chief complaint と同じ |
| health risk | 健康リスク | |
| adverse reaction / allergy / intolerance | 有害反応 / アレルギー / 不耐症 | 2026-09-25 決定: intolerance はとりあえず「不耐症」（problem_diagnosis 校正版と同じ）。「不耐性」との使い分けはあるので、adverse_reaction_risk の校正で見直す |
| exclusion | 除外 | |
| Common Terminology Criteria for Adverse Events | 有害事象共通用語規準（CTCAE） | JCOG 訳 |
| Guillain-Barre Syndrome / acute motor axonal neuropathy | ギラン・バレー症候群 / 急性運動性軸索型ニューロパチー | |
| qualifier | 修飾子 | 単独で用語集を構成するものとして「修飾子」を用いることとする。用語集とは関わりなく資源言語の語句として診断名に付属して意味を加えるものは修飾語として区別する。 |
| episodicity: new / ongoing / indeterminate | エピソード区分：新規 / 継続中 / 判定不能 | problem_qualifier |
| active / inactive | アクティブ / インアクティブ |  |
| current / past | 現病 / 既往 | 診断、病歴の文脈では現在、過去よりもこちらが適切と考えられる |
| diagnostic status: preliminary / working / established / refuted | 診断状況：予備的 / 暫定 / 最終 / 否定 | 診断確度（疑い / 推定 / 確定）とは別軸。校正（2026-09-11）で「診断の段階」→「診断状況」、「初期」→「予備的」 |
| diagnostic category: principal diagnosis / secondary diagnosis / complication | 診断区分：主病名 / 副病名 / 合併症 | Category＝区分（校正 2026-09-11） |
| comorbid condition | 併存疾患 | |
| occurrence: first occurrence / recurrence | 発症区分：初発 / 再発 | recurrence＝再発（腫瘍学の慣用）。2026-09-20 に「発生区分」から変更（値が初発／再発なので発症で揃える）。problem_qualifier at0071、symptom_sign at0186。因子の occurrence は「発生」のまま |
| admission diagnosis | 入院時診断 | DRG 報告用 |
| course label: acute / chronic / acute-on-chronic | 経過区分：急性 / 慢性 / 慢性疾患の急性増悪 | at0094 text に合わせた（校正 2026-09-11） |
| resolution phase: resolved / resolving / not resolving / relapsed | 治癒段階：治癒 / 回復中 / 未回復 / 再燃 | at0083 text に合わせ「治癒段階」（校正 2026-09-11） |
| remission status: in remission / not in remission | 寛解状態：寛解中 / 非寛解 | |
| level of control: controlled / not controlled | コントロール状況：コントロール良好 / コントロール不良 | 校正（2026-09-11）で「コントロール状態」→「コントロール状況」 |
| progression: improving / stable / worsening | 進行状況：改善 / 安定 / 悪化 | |
| indeterminate | 判定不能 |  |
| disorder category | 疾患区分 | 例：がん、精神保健および／または依存症、感染症、希少疾患 |
| episode of care | ケアエピソード | |
| DRG | DRG | 英字のまま |
| Story/History | 病歴 | OBSERVATION.story 概念名。story 校正（2026-09-11）で「ストーリー・病歴」→「病歴」 |
| story (narrative element) | 病歴の記述 | OBSERVATION.story at0004。対比文脈（story と history を並べるとき）の story は「語り」。keywords では検索語として「ストーリー」を併記可 |
| clinical history | 病歴 | |
| Event Series | Event Series | HISTORY の内部ノード名。Tree と同じく訳さない |
| Any event | 任意のイベント | OBSERVATION の既定イベント名（校正済み 2026-09-20） |
| structured detail | 構造化された詳細記録 | CLUSTER スロット。story 校正（2026-09-11）で「詳細記録」に揃えた |
| personal health record | 個人健康記録 | PHR |
| clinical questionnaire / questionnaire | 臨床問診票 / 問診票 | 校正（2026-09-12）で「質問票」→「問診票」。screening questionnaire＝スクリーニング問診票 |
| health event | 健康イベント | CLUSTER.health_event |
| care-giver | 介護者 | carer と同じ |
| narrative | 叙述 | narrative description＝叙述的な記述 |
| clinical synopsis | 臨床要約 | EVALUATION.clinical_synopsis 概念名（校正済み 2026-09-20。他候補：臨床サマリー） |
| synopsis (element) | 要約 | at0002 |
| epicrisis | エピクリーゼ | keywords（校正済み 2026-09-20。他候補：退院時総括） |
| meta observation | メタ観察 | clinical_synopsis use |
| report (document) | 報告書 | COMPOSITION.report |
| List | List | 内部ノード名。訳さない |
| ad hoc heading | 仮見出し | SECTION.adhoc 概念名。校正（2026-09-13）で「任意見出し」→「仮見出し」。テンプレートで改名される前提 |
| section heading / section header | セクション見出し | |
| renamed in a template | テンプレート内で名前を変更 | |
| symptom / sign / reported sign | 症状 / 徴候 / 報告された徴候 | CLUSTER.symptom_sign |
| Symptom/Sign name | 症状・徴候の名称 | at0001 |
| description (element) | 説明 | 叙述的な記述を入れる要素名（symptom_sign at0002 ほか） |
| pattern | パターン | symptom_sign at0003 |
| character | 性状 | symptom_sign at0189 |
| nadir | 最悪時 | symptom_sign at0200 |
| onset timing | 発症時期 | symptom_sign at0164 |
| episode onset / episode duration | エピソードの発症日時 / エピソードの持続期間 | symptom_sign at0152 / at0028 |
| previous episodes / number of previous episodes | 過去のエピソード / 過去のエピソードの回数 | symptom_sign at0146 / at0031 |
| associated symptom/sign | 随伴症状・徴候 | symptom_sign at0063 |
| factor / factor detail | 因子 / 因子の詳細 | symptom_sign |
| modifying / precipitating / resolving factor | 修飾因子 / 誘発因子 / 消失因子 | symptom_sign at0018 / at0165 / at0190（消失因子に統一 2026-09-20。resolve は症状・徴候では「消失」、プロブレム・診断では「治癒」、remission は「寛解」。旧「寛解因子」は OPQRST の慣用。description の resolution は「消失」） |
| effect: relieves / no effect / worsens | 影響：軽減 / 影響なし / 増悪 | symptom_sign at0017。at0155 Impact も「影響」 |
| progression (symptom): improving / unchanged / worsening / resolved | 進行状況：改善 / 不変 / 悪化 / 消失 | symptom_sign at0180。Unchanged＝不変（qualifier の Stable＝安定 とは別語） |
| severity category / severity rating | 重症度 / 重症度評価 | symptom_sign at0021 / at0198 |
| resolution date/time (symptom/sign) | 消失日時 | symptom_sign at0161。症状・徴候の resolution は「消失」、プロブレム・診断の resolution は「治癒」（problem_diagnosis 治癒した日時）と訳し分ける（校正 2026-09-12） |
| time interval | 時間間隔 | symptom_sign at0171 / at0195 |
| screening details (slot) | スクリーニングの詳細 | OBSERVATION.symptom_sign_screening |
| VAS / NRS | VAS / NRS | 英字のまま |
| heartburn / claudication | 胸やけ / 跛行 | 例示 |
| person (CLUSTER.person) | 人 | 概念名（校正 2026-09-19 で確定）。subject 以外の人一般 |
| name (person) | 氏名 | MML4 人名表現形式・個人情報形式の「氏名」（校正 2026-09-19 で確定） |
| structured name | 構造化された人名 | CLUSTER.structured_name（概念名は #8 で確定） |
| identifier | 識別子 | person at0003。MML4 の Id 形式は「ID」 |
| role (person) | 役割 | person at0004。健康記録の対象者との関係または役割（校正 2026-09-19 で確定） |
| electronic communication | 電子的な連絡先 | CLUSTER.electronic_communication（targets #10）。person 校正（2026-09-19）で「電子的連絡先」→「電子的な連絡先」 |
| organisation (slot in person) | 組織 | 医療機関に限らないので「組織」。organisation.v1 の概念名は #6 で確定 |
| additional details (slot) | 追加の詳細情報 | electronic_communication 校正（2026-09-19）で「追加の詳細」→「追加の詳細情報」。person.v1 at0008 にも波及 |
| photo | 写真 | |
| label (person) | ラベル（識別用の説明） | person at0011（校正 2026-09-19） |
| demographic register / index | 登録簿 / 一覧（address.v1 では 住所登記簿 / 公式の住所一覧） | 校正 2026-09-20 で確定。「インデックス」「デモグラフィック登録簿」は使わない（患者マスターインデックス（MPI）は固有名として残す） |
| Master Patient Index / Health Provider Index | 患者マスターインデックス（MPI） / 医療従事者名簿（Health Provider Index） | person 校正（2026-09-19）で確定 |
| Demographic Information Model | デモグラフィック情報モデル | openEHR RM（校正済み 2026-09-20） |
| next-of-kin | 近親者 | |
| copyholder / contact person / family member details / specimen collector details / witness (slots) | 写し保有者 / 連絡担当者 / 家族構成員の詳細 / 検体採取者の詳細 / 目撃者 | 未訳 archetype のスロット名の仮訳（校正済み 2026-09-20。該当 archetype の翻訳時に確定） |
| MML4 人名表現形式: family / given / middle / fullname / prefix / degree | 姓 / 名 / ミドルネーム / フルネーム / 肩書き（敬称） / 学位 | skoba/mml doc/MML4/name.adoc。structured_name.v1 で使う |
| MML4 住所表現形式: full / prefecture / city / town / homeNumber / zip / countryCode | 一連住所 / 都道府県 / 市・区・郡 / 町・村 / 番地（丁目・建物名・部屋番号） / 郵便番号 / 国コード | doc/MML4/address.adoc。address.v1 で使う |
| MML4 住所の種類: current / permanent / mailing / business / office / home / birth | 現住所 / 本籍 / 郵送先 / 勤務先 / 事務所 / 自宅 / 出生地 | MML0002（要確認。address.v1 の値セットと照合） |
| MML4 電話番号表現形式: area / city / number / extension / full / country / memo / telEquipType | 市外局番 / 局番 / 加入番号 / 内線番号 / 一連電話番号 / 国番号 / メモ（使用時間帯など） / 装置の種類 | doc/MML4/phone.adoc。electronic_communication.v1 で使う |
| MML4 施設情報形式 / 診療科情報形式 | 施設（施設名称・施設 ID） / 診療科（診療科名称・診療科 ID） | doc/MML4/facility.adoc, department.adoc。organisation.v1 で使う |
| MML4 Id 形式: type / checkDigit / checkDigitSchema | ID の種類 / チェックディジット / チェックディジット方式 | doc/MML4/id.adoc |
| title (name) | 敬称 | structured_name at0001。MML4 prefix＝肩書き（校正 2026-09-20 で確定。他候補：肩書き、称号） |
| given name / family name | 名 / 姓 | structured_name at0002 / at0005（MML4 人名表現形式） |
| suffix (name) | 接尾辞 | structured_name at0006（校正 2026-09-20 で確定。他候補：サフィックス）。MML4 degree＝学位 はここ |
| first name / middle name / preferred name / nickname | ファーストネーム / ミドルネーム / 通称 / ニックネーム | structured_name at0002 comment |
| name usage | 氏名の用途 | structured_name use / misuse |
| ISO 22220 | ISO 22220 | 英字のまま |
| address line | 住所行 | address.v1 at0001。日本では町域〜部屋番号を 1 行（校正 2026-09-20 で確定） |
| city/town | 市区町村 | address.v1 at0002。政令指定都市は市＋区。JIS X 0402（localisation-ja.md） |
| district/county | 地区／郡 | address.v1 at0003。日本では町村の郡（校正 2026-09-20 で確定） |
| state/territory/province | 都道府県／州 | address.v1 at0004。JIS X 0401（校正 2026-09-20 で確定） |
| postal code / postcode / ZIP code | 郵便番号 / ポストコード / ZIP コード | address.v1 at0005。日本は 7 桁 |
| country | 国 | ISO 3166-1 alpha-2（日本は JP） |
| latitude / longitude / altitude | 緯度 / 経度 / 高度 | address.v1 |
| address type: physical / postal / both | 種別：物理的所在地 / 郵送先 / 両方 | address.v1 at0010（校正 2026-09-20 で確定） |
| address use: business / residential / temporary accommodation | 用途：事業所 / 自宅 / 一時滞在先 | address.v1 at0014。MML4 business＝勤務先、home＝自宅（校正 2026-09-20 で確定） |
| map URL | 地図 URL | |
| structured address (slot) | 構造化された住所表記 | address.v1 at0020。structured_address_jp を入れる想定 |
| geolocation code / geocode | 位置情報コード / ジオコード | address.v1 at0021（校正 2026-09-20 で確定） |
| address lookup service | 住所検索サービス | |
| landmark | 目印となる場所 | keywords では「目印」 |
| street-level | 街区レベル | address.v1 |
| type (electronic communication) | 種別 | electronic_communication.v1 at0001。address.v1 の Type に合わせる |
| value (electronic communication) | 値 | electronic_communication.v1 at0002。番号・メールアドレス等を含む（校正 2026-09-20 で確定。他候補：連絡先の値） |
| purpose (electronic communication) | 用途 | electronic_communication.v1 at0003。業務用・個人用を区別する（校正 2026-09-20 で確定。他候補：目的） |
| telephone / phone | 電話 | 一般語（keywords など）。値セットの「Telephone (excluding mobile telephone)」は固定電話 |
| mobile (cellular) telephone / telephone (excluding mobile telephone) | 携帯電話 / 固定電話 | electronic_communication.v1 at0005 / at0006 |
| email / email address / fax | 電子メール / 電子メールアドレス / ファクシミリ | electronic_communication.v1 at0007 / at0002 comment / at0009 |
| pager | ポケットベル | electronic_communication.v1 at0008（校正 2026-09-20 で確定。他候補：ページャー、無線呼出受信機）。日本語での認知しやすさを優先 |
| business use / personal use / both business and personal use | 業務用 / 個人用 / 業務用・個人用の両方 | electronic_communication.v1 at0010 / at0011 / at0012。場所ではなく用途を表す |
| area code / country code (telephone) / landline phone number | 市外局番 / 国番号 / 固定電話番号 | electronic_communication.v1 at0002 comment。MML4 電話番号表現形式に合わせる |
| chat / social media / asynchronous / communication | チャット / ソーシャルメディア / 非同期 / 通信 | electronic_communication.v1 keywords。SoMe は英字のまま保持 |
| video conferencing / voice calls | ビデオ会議 / 音声通話 | electronic_communication.v1 at0001 comment / at0005 description。SMS は英字のまま保持 |
| parent organisation | 親組織 | organisation.v1 at0021。企業に限らない上位組織を表す（校正 2026-09-19 で確定） |
| sub-organisation / subsidiary / satellite clinic | 傘下組織 / 子会社 / 分院 | organisation.v1 use, at0021 description。校正（2026-09-19）で「下部組織」→「傘下組織」 |
| registered business / local community support group | 登録された事業者 / 地域の支援団体 | organisation.v1 use。正式な組織と非公式な集まりを区別する（校正 2026-09-19 で確定） |
| healthcare practice group / payer / insurer | 診療グループ / 支払機関 / 保険者 | organisation.v1 at0000 comment。組織の例示であり、日本の特定の法人形態には限定しない。校正（2026-09-19）で「支払者」→「支払機関」 |
| department (organisation example) | 診療部門 | organisation.v1 at0000 comment。組織の例示（校正 2026-09-19 で確定）。MML4 診療科情報形式の「診療科」とは別 |
| oncologist / palliative care home nursing service | 腫瘍専門医 / 緩和ケアの訪問看護サービス | organisation.v1 at0004 comment。oncologist は原文どおり人の呼称を保持（校正 2026-09-19 で確定） |
| informal support network | 非公式な支援ネットワーク | organisation.v1 at0004 comment。正式な組織に限らない支援のつながり（校正 2026-09-19 で確定） |
| location of care | ケアの実施場所 | organisation.v1 misuse。参照モデルの属性で記録する場所（校正 2026-09-19 で確定） |
| network / group (organisation) | ネットワーク / 集団 | organisation.v1 keywords。法人格を持つ組織に限らない（校正 2026-09-19 で確定） |
| Content / Content name (media file) | コンテンツ / コンテンツ名 | media_file at0001 / at0002。ファイル本体とその名称を区別する（校正 2026-09-20 で確定。他候補：内容 / 内容名） |
| Created (media file) | 作成日時 | media_file at0004。部分的な日付や期間も含む（校正 2026-09-19 で確定。他候補：作成時期） |
| Source device | 作成機器 | media_file at0011。ファイルの生成・作成に用いた機器（校正 2026-09-20 で確定。他候補：取得元機器） |
| Creator | 作成者 | media_file at0012。個人と組織の両方を含む（校正 2026-09-19 で確定。他候補：制作者） |
| metadata | メタデータ | 既存の additional metadata＝追加メタデータに合わせる（校正済み 2026-09-20。他候補：付帯情報） |
| modality / view / aspect (radiographic image) | 撮影法 / 撮影方向 / 観察方向 | media_file use。画像の取得方法と方向を区別する（校正 2026-09-19 で確定。他候補：モダリティ / 撮影像 / 側面） |
| scanned pathology slide | 病理標本スライドのスキャン画像 | media_file use。保存するデジタル画像を表す（校正 2026-09-19 で確定。他候補：スキャンした病理標本） |
| clinical device / ECG machine | 医療機器 / 心電計 | media_file use。データを出力する機器（校正 2026-09-19 で確定。他候補：臨床機器 / 心電図装置） |
| information resource / knowledge base reference | 情報資料 / 知識ベースへの参照 | media_file misuse の参照先の意味。CLUSTER.information_resource / CLUSTER.knowledge_base_reference は英字のまま（校正 2026-09-19 で確定。他候補：情報資源 / ナレッジベース参照） |
| healthcare process / health record | 医療プロセス / 健康記録 | media_file.v1（2026-09-19）。health record は person.v1 misuse と同じ |
| RM attributes / Reference Model attributes | 参照モデルの属性 | media_file.v1。organisation.v1 misuse（校正済み）に合わせる |
| Multimedia data type | Multimedia データ型 | DV_MULTIMEDIA を指す。データ型名は英字のまま（person.v1 の「DV_IDENTIFIER データ型」と同じ扱い） |
| image / audio / text / video / application / file / multimedia / digital / document / voice | 画像 / 音声 / テキスト / 動画 / アプリケーション / ファイル / マルチメディア / デジタル / 文書 / 録音 | media_file keywords（校正 2026-09-19 で確定。他候補：video＝映像、voice＝声） |
| radiological image / clinical finding | 放射線画像 / 臨床所見 | media_file use（校正 2026-09-19 で確定。他候補：放射線診断画像 / 診療所見） |
| burn / wound / video consultation | 熱傷 / 創傷 / ビデオ診察 | media_file use, at0002 comment（校正 2026-09-19 で確定。他候補：やけど / 傷 / オンライン診察） |
| temple / forehead (temperature site) | 側頭部 / 前額部 | body_temperature.v2 at0060 / at0061（校正 2026-09-22 で確定。こめかみ / 額 は不採用） |
| confounding factors | 交絡因子 | body_temperature.v2 at0066。CKM 既存の body_weight.v2 at0025 の ja 訳も「交絡因子」（前例あり） |
| location of measurement / structured measurement location | 測定部位 / 構造化された測定部位 | body_temperature.v2 at0021 / at0064。校正 2026-09-22 で既存訳の「計測」を「測定」に統一（measure＝測定） |
| device (measurement) | 機器 | body_temperature.v2 at0059（既存訳）。media_file の Source device＝作成機器 とは別 |
| inguinal skin crease | 鼠径溝 | body_temperature.v2 at0055。校正 2026-09-22 で既存訳「鼠径ひだ状皮膚」から変更 |
| measure / measurement | 測定 | 「計測」は使わない（body_temperature 校正 2026-09-22） |

| Body site name | 身体部位名 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| Laterality | 側性 | 校正 2026-09-23 で確定: 側性（他候補: 左右）院内がん登録・画像レポートの用語に合わせる。 |
| Left | 左 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| Right | 右 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| Alternative structure (slot) | 代替の構造化表現 | 校正 2026-09-23 で確定: 代替の構造化表現（他候補: 代替構造）構造化された身体部位表現と語感を揃える。 |
| Multimedia representation (slot) | マルチメディア表現 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| Anatomical Line | 解剖学的基準線 | 校正 2026-09-23 で確定: 解剖学的基準線（他候補: 基準線、体表基準線）解剖学的構造を基準とする線であることを明確にする。 |
| Midaxillary line | 中腋窩線 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| Anterior axillary line | 前腋窩線 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| Posterior axillary line | 後腋窩線 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| Mid-clavicular line | 鎖骨中線 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| Mid-pupillary line | 瞳孔中心線 | 校正 2026-09-23 で確定: 瞳孔中心線（他候補: 瞳孔中線、瞳孔線）正面視で瞳孔の中心を通るという定義に合わせる。 |
| Midline | 正中線 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| Mid-scapular line | 肩甲線 | 校正 2026-09-23 で確定: 肩甲線（他候補: 肩甲骨中線）肩甲骨下角を通る垂線という定義に合わせ、指定された scapular line の訳を採用する。 |
| aspect (anatomical) | 面 | media_file の aspect（観察方向）とは別。校正 2026-09-23 で「方向」→「面」に確定。旧候補: 方向（値セットが近位・遠位・上方などの方向用語であるため。media_file の観察方向とは区別する。 |
| Specific site | 特定部位 | 校正 2026-09-23 で確定: 特定部位（他候補: 詳細部位）身体部位内の特定の領域や点を示すため。 |
| Medial | 内側 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| Lateral | 外側 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| Superior | 上方 | 校正 2026-09-23 で確定: 上方（他候補: 上）方向を示す値であることを明確にする。 |
| Inferior | 下方 | 校正 2026-09-23 で確定: 下方（他候補: 下）方向を示す値であることを明確にする。 |
| Anterior | 前方 | 校正 2026-09-23 で確定: 前方（他候補: 前）方向を示す値であることを明確にする。 |
| Posterior | 後方 | 校正 2026-09-23 で確定: 後方（他候補: 後）方向を示す値であることを明確にする。 |
| Proximal | 近位 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| Distal | 遠位 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| Palmar | 掌側 | 校正 2026-09-23 で確定: 掌側（他候補: 手掌側）指定案を採用し、足底側・背側と対になる方向を表す。 |
| Plantar | 足底側 | 校正 2026-09-23 で確定: 足底側（他候補: 底側）足底を指すことを明確にする。 |
| Mid | 中央 | 校正 2026-09-23 で確定: 中央（他候補: 中間）身体部位の中央を示すため。 |
| Oral | 口側 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| Anal | 肛門側 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| Deep | 深部 | 校正 2026-09-23 で確定: 深部（他候補: 深層）層ではなく表面から離れる方向を示すため。 |
| Superficial | 浅部 | 校正 2026-09-23 で確定: 浅部（他候補: 浅層）層ではなく表面に向かう方向を示すため。 |
| Dorsal | 背側 | 手背・足背の側。掌側・足底側の対語であり、後方の同義語ではない |
| Right and left | 左右両側 | 校正 2026-09-23 で「両側」→「左右両側」に確定（両側に及ぶことを明確にする。本文の Left and right も同じ値として訳す。 |
| anatomical position | 解剖学的正位 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| paired structure / paired organ | 対をなす構造 / 対をなす臓器 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| apex beat | 心尖拍動 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| 5th intercostal space | 第 5 肋間 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| cubital fossa | 肘窩 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| costal margin | 肋骨弓 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| McBurney's point | マックバーニー点 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| upper right quadrant | 右上腹部 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| interphalangeal joint of the great toe | 母趾の趾節間関節 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| vermilion border | 赤唇縁 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| digit | 指（手指・足趾） | anatomical_location.v1（1.5.1）。指定訳を採用 |
| laceration | 裂傷 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| tenderness | 圧痛 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| lower limb | 下肢 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| umbilicus | 臍 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| axilla | 腋窩 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| axillary skinfold | 腋窩ひだ | anatomical_location.v1（1.5.1）。指定訳を採用 |
| clavicle | 鎖骨 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| pupil | 瞳孔 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| scapula | 肩甲骨 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| macroscopic anatomical terms | 肉眼解剖学の用語 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| fetus in utero | 子宮内の胎児 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| topographic anatomy | 局所解剖学 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| pre-coordinated term | 事前調整された用語 | anatomical_location.v1（1.5.1）。指定訳を採用 |
| appendage | 付属器 | 校正 2026-09-23 で「付属肢」→「付属器」に確定（指定案を採用する。limb、digit と並列される appendage の範囲は確認が必要。 |
| multiaxial / postcoordinated | 多軸 / 事後調整された | 校正 2026-09-23 で確定: 多軸／事後調整された（他候補: 複数の軸による／後から組み合わせた）multiaxial／postcoordinated の訳。事前調整されたとの対応を優先する。 |
| termset / semantic querying | 用語セット / 意味に基づく検索 | 校正 2026-09-23 で確定: 用語セット／意味に基づく検索（他候補: 用語集合／意味的照会）termset／semantic querying の訳。用語セットは値セットと区別し、検索は日本語としての読みやすさを優先する。 |
| social summary | 生活歴要約 | EVALUATION.social_summary.v1 概念名。校正 2026-09-25 で「社会歴要約」→「生活歴要約」（social history＝生活歴に合わせる） |
| social history | 生活歴 | 校正 2026-09-25 で「社会歴」→「生活歴」に確定 |
| social circumstances / social experiences | 生活状況 / 社会的経験 | 校正 2026-09-25 で「社会的状況」→「生活状況」に確定 |
| lifestyle | 生活習慣 | 校正 2026-09-25 で確定: 生活習慣（他候補: ライフスタイル）飲酒・喫煙・食事・身体活動を指す文脈で指定候補を採用する。 |
| living arrangements | 居住状況 | 校正 2026-09-25 で確定: 居住状況（他候補: 生活環境、同居状況）住まいと同居者の状況を含む表現として指定候補を採用する。 |
| occupation / employment | 職業 / 就労 | 校正 2026-09-25 で確定: 職業／就労（他候補: 職種／雇用）職業の種類と働くことを区別する。social_summary.v1 keywords / use。 |
| social supports | 社会的支援 | 校正 2026-09-25 で確定: 社会的支援（他候補: ソーシャルサポート）制度による支援だけでなく周囲の人による支援も含む。 |
| relationships with others | 他者との関係 | 校正 2026-09-25 で確定: 他者との関係（他候補: 対人関係）関係の種類を限定しない表現とする。 |
| social / family / education / environment / housing / finances / religion | 社会 / 家族 / 教育 / 環境 / 住居 / 経済状況 / 宗教 | 校正 2026-09-25 で確定: 経済状況（他候補: 家計）finances は収入・資産などを含む広い表現とする。他は social_summary.v1 の一般語。 |
| alcohol, tobacco and other substance use | 飲酒、喫煙やその他の物質使用 | 校正 2026-09-25 で「タバコの使用」→「喫煙」に確定 |
| diet and nutrition / physical activity | 食事と栄養 / 身体活動 | 校正 2026-09-25 で確定: 食事と栄養／身体活動（他候補: 食生活と栄養／運動）diet を減量食、physical activity を運動に限定しない。 |
| summary (element) | 要約 | social_summary.v1 at0002。既存の synopsis（要約）と揃える。 |

| hypersensitivity | 過敏症 | adverse_reaction_risk.v2（2.0.2）。指定訳。allergy＝アレルギー、intolerance＝不耐症と区別する。 |
| causative agent / causative substance | 原因物質 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: 指定案。未確定の Substance は「物質」。 |
| substance / specific substance / class of substance | 物質 / 特定の物質 / 特定の分類に属する物質 | adverse_reaction_risk.v2。校正 2026-09-25 で確定。class of substance は「ペニシリン系」などの区分。文中では「物質の分類」も可 |
| agent | 作用物質 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: 他候補は因子、薬剤。physical agents／infectious agents は物理的因子／感染性因子と文脈訳する。 |
| exposure / reaction / manifestation | 曝露 / 反応 / 症状 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: 指定案。manifestation は発現した症状を指す。 |
| reaction event / reaction event summary | 反応イベント / 反応イベントの要約 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: CLUSTER.adverse_reaction_event の概念名候補「有害反応イベント」に合わせる。 |
| criticality: low / high | 重症度：低 / 高 | adverse_reaction_risk.v2 at0101。校正 2026-09-25 で「重大性」→「重症度」（JP-CLINS eCS の表記「重症度（criticality）」に合わせる。JP Core は重要度）。openEHR では将来曝露のリスク予測で、反応の重症度（adverse_reaction_event の Severity）とは別。event 側は「反応の重症度」で区別する |
| certainty / verification status | 確度 / 検証状態 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: 指定案。診断確度に揃える。検証状況、確認状況も候補。 |
| verification status: unconfirmed / confirmed / refuted | 検証状態：未確認 / 確認済み / 否定 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: [JP-CLINS](https://jpfhir.jp/fhir/clins/ig/StructureDefinition-JP-AllergyIntolerance-eCS.html) の未確認／確認済み／否定されたを参照し、否定は既存訳に揃える。診断確度の confirmed＝確定とは文脈を区別する。 |
| propensity | 素因 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: 他候補は傾向。遺伝的素因に限定しない。 |
| reaction type / reaction mechanism / intolerance mechanism | 反応の種類 / 反応の機序 / 不耐症の機序 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: 指定案に合わせる。種類と機序を区別する。 |
| onset of last reaction / onset of first reaction | 反応が起きた直近の日時 / 反応が最初に起きた日時 | adverse_reaction_risk.v2 at0117 / at0133。校正 2026-09-25 で確定（「最終反応の発症」「初回反応の発症」は不採用） |
| immune-mediated / non-immune-mediated | 免疫介在性 / 非免疫介在性 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: 指定案。原文のハイフンなし表記も同じ。 |
| drug / medication / food / environmental / biologic | 薬剤 / 薬剤 / 食物 / 環境 / 生物学的製剤 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: 指定案。biological products も生物学的製剤。環境中の物質の値は Other＝その他に含まれる。 |
| supporting clinical record information | 裏付けとなる臨床記録情報 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: 他候補は関連する臨床記録情報。 |
| active/inactive status | アクティブ・インアクティブの状態 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: 既存の active／inactive と status の訳を優先する。 |
| incipients / excipients | 成分 / 賦形剤 | adverse_reaction_risk.v2 use。incipients は excipients と対で用いられており成分（有効成分）の意で訳す（原文の語としては非標準。校正 2026-09-25 で確定） |
| pseudo-allergic reaction / side effect / drug toxicity | 偽アレルギー反応 / 副作用 / 薬剤毒性 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: 他候補は非アレルギー性過敏反応／薬物毒性。 |
| sensitivity / toxicity / anaphylaxis / allergen | 感受性 / 毒性 / アナフィラキシー / アレルゲン | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: sensitivity は過敏性も候補。hypersensitivity と区別する。 |
| re-challenge / under corticosteroid cover | 再負荷 / 副腎皮質ステロイドの予防的投与下 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: 他候補は再投与／副腎皮質ステロイド併用下。 |
| relative contra-indication / absolute contra-indication | 相対的禁忌 / 絶対的禁忌 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: 有害反応リスクの Low／High の説明。他候補は相対禁忌／絶対禁忌。 |
| adverse / effect / chemical / supplement / medicine / natural remedies / immunological / non-immunological | 有害 / 作用 / 化学物質 / サプリメント / 医薬品 / 自然療法 / 免疫学的 / 非免疫学的 | adverse_reaction_risk.v2（2.0.2）。校正 2026-09-25 で確定: keywords の対応語。effect は修飾因子の影響とは文脈を区別する。 |
| Adverse reaction event (concept) | 有害反応イベント | adverse_reaction_event.v1（1.0.2）。adverse_reaction_risk.v2 の「反応イベントの要約」に合わせる。校正 2026-10-13 で確定（他候補: 有害反応事象） |
| Manifestation (element) | 症状 | adverse_reaction_event.v1 at0006。manifestation＝症状（既存行）に従う。description の symptoms and/or signs は「症状や徴候」。校正 2026-10-13 で確定（他候補: 発現症状、症状・徴候） |
| certainty (reaction event): confirmed / unconfirmed / refuted | 確度：確認済み / 未確認 / 否定 | adverse_reaction_event.v1 at0002 / at0005 / at0026 / at0027。adverse_reaction_risk.v2 の検証状態の値と同じ語 |
| Reaction description / Exposure description / Clinical management description | 反応の説明 / 曝露の説明 / 臨床的対応の説明 | adverse_reaction_event.v1 at0007 / at0018 / at0020。description (element)＝説明 に従う |
| Onset of reaction / Duration of reaction / Severity of reaction | 反応の発症日時 / 反応の持続期間 / 反応の重症度 | adverse_reaction_event.v1 at0008 / at0009 / at0010。値が日時なので「日時」を付けた。校正 2026-10-13 で確定（他候補: 反応の発症） |
| severity of reaction: mild / moderate / severe | 軽症 / 中等症 / 重症 | adverse_reaction_event.v1 at0011〜at0013。symptom_sign.v2 の重症度の値と同じ。description の mild / moderate / severe physiological effects は軽度 / 中等度 / 重度の生理的な影響 |
| Initial exposure / Duration of exposure / Route of exposure | 初回曝露日時 / 曝露の持続期間 / 曝露経路 | adverse_reaction_event.v1 at0015 / at0016 / at0017。校正 2026-10-13 で確定（他候補: 初回曝露 / 曝露の経路） |
| clinical management | 臨床的対応 | adverse_reaction_event.v1 at0020 / at0021。反応に対して行った処置・治療全般。校正 2026-10-13 で確定（他候補: 臨床管理、治療） |
| Reaction details / Exposure details / Clinical management details / Reporting details (slots) | 反応の詳細情報 / 曝露の詳細情報 / 臨床的対応の詳細情報 / 報告の詳細情報 | adverse_reaction_event.v1 at0014 / at0019 / at0021 / at0022。Details (slot)＝詳細情報 に従う |
| Information source (slot) / provenance | 情報源 / 情報の出所 | adverse_reaction_event.v1 at0023。校正 2026-10-13 で確定（他候補: 情報の出所） |
| regulatory bodies / clinical trial / specialist allergist or immunologist | 規制当局 / 臨床試験 / アレルギーや免疫学の専門医 | adverse_reaction_event.v1 use |
| grading / media representation | 重症度分類 / 媒体による表現 | adverse_reaction_event.v1 at0014 comment。校正 2026-10-13 で「グレード分類」→「重症度分類」、「メディアによる表現」→「媒体による表現」に確定。anatomical_location.v1 の Multimedia representation＝マルチメディア表現とは別語 |
| parent archetype / nested within (archetype) | 親archetype / 〜の中に入れ子にした | adverse_reaction_event.v1 use, at0001 comment |
| Infectious disease summary (concept) | 感染症要約 | infectious_disease_summary.v0（0.0.1-alpha）。targets の訳語案。social_summary＝生活歴要約に揃えて「要約」。校正 2026-11-28 で確定（他候補: 感染症サマリー） |
| immune status / description of immune status | 免疫状態 / 免疫状態の説明 | infectious_disease_summary.v0 at0003 / at0042。assertion は「判断」。校正 2026-11-28 で確定（他候補: 免疫の状態） |
| confirmed immune / assumed immune / acute infection / chronic infection / carrier / not immune / non-responder | 免疫あり（確認済み） / 免疫あり（推定） / 急性感染 / 慢性感染 / キャリア / 免疫なし / 不応答者 | infectious_disease_summary.v0 at0003 comment の例示（要確認。他候補: 保菌者 / ワクチン不応答者） |
| diagnostic evidence / immunisation history | 診断上の根拠 / 予防接種歴 | infectious_disease_summary.v0 at0003 comment。CLUSTER.diagnostic_evidence_summary / EVALUATION.immunisation_summary は英字のまま |
| Evidence (slot) / No evidence | 根拠 / 根拠なし | infectious_disease_summary.v0 at0046 / at0050。adverse_reaction_risk.v2 の clinical evidence＝臨床的根拠に合わせる。Evidence＝根拠 は校正 2026-11-28 で確定（他候補: 証拠、エビデンス）。at0050 根拠なし は要確認のまま |
| Previous infection? : confirmed / suspected / no evidence | 感染の既往：確認済み / 疑い / 根拠なし | infectious_disease_summary.v0 at0047〜at0050。ラベルに「?」は付けない。校正 2026-11-28 で「既往感染」→「感染の既往」に確定（他候補: 過去の感染、既感染） |
| last clinically asserted, affirmed or confirmed | 臨床的に最後に表明、確認、または確定された | infectious_disease_summary.v0 at0021 description。他 archetype の Last updated（最後に更新された日付）とは原文が異なる。校正 2026-11-28 で確定 |

| Medication order | 薬剤オーダー | medication_order.v3 at0000。要確認: 薬剤オーダー（他候補: 処方オーダー）ワクチン・栄養製品・治療用品も含むため、処方より広い語を採用する。 |
| Overall directions description | 用法・用量の記述 | medication_order.v3 at0009。要確認: 用法・用量の記述（他候補: 用法の全体記述）用量とタイミングを含む全体の指示を示す画面ラベルとする。 |
| Order start criterion | オーダー開始基準 | medication_order.v3 at0011。指定訳を採用。 |
| Order start date/time | オーダー開始日時 | medication_order.v3 at0012。指定訳を採用。 |
| Order stop date/time | オーダー終了日時 | medication_order.v3 at0013。指定訳を採用。 |
| Order stop criterion | オーダー終了基準 | medication_order.v3 at0016。指定訳を採用。 |
| Additional instruction | 追加の指示 | medication_order.v3 at0044。指定訳を採用。 |
| Parsable directions | 構文化された用法 | medication_order.v3 at0047。要確認: 構文化された用法（他候補: 機械可読な用法）構文解析できるテキストを表し、構造化された指示のSLOTと区別する。 |
| Duration of order completed | 完了したオーダー期間 | medication_order.v3 at0050。要確認: 完了したオーダー期間（他候補: 実施済みのオーダー期間）全体の治療期間のうち、このオーダーの発行前に完了した期間を表す。 |
| Maximum dose | 最大用量 | medication_order.v3 at0051。指定訳を採用。 |
| Allowed period | 許容期間 | medication_order.v3 at0053。指定訳を採用。 |
| Administrations completed | 完了した投与回数 | medication_order.v3 at0060。要確認: 完了した投与回数（他候補: 投与済み回数）このオーダーの発行前に完了した回数を含む指定案を採用する。 |
| Medication safety | 薬剤安全性 | medication_order.v3 at0062。要確認: 薬剤安全性（他候補: 投薬の安全性）薬剤オーダーの安全性に関する情報をまとめる指定案を採用する。 |
| Exceptional safety override? | 例外的な安全性オーバーライド | medication_order.v3 at0064。要確認: 例外的な安全性オーバーライド（他候補: 安全性警告の例外的解除）overrideはオーバーライドに統一し、指定のラベルを採用する。 |
| Dispense amount | 調剤量 | medication_order.v3 at0065。指定訳を採用。 |
| Authorisation directions | 承認の指示 | medication_order.v3 at0069。要確認: 承認の指示（他候補: 承認に関する指示）自己投与、発行、承認、再承認の地域差を扱うSLOTの指定案を採用する。 |
| Medication item | 薬剤名 | medication_order.v3 at0070。要確認: 薬剤名（他候補: 薬剤、医薬品）画面ラベルとして簡潔にし、名称を記録する項目であることを示す。 |
| Route | 投与経路 | medication_order.v3 at0091。指定訳を採用。 |
| Administration method | 投与方法 | medication_order.v3 at0094。指定訳を採用。 |
| Administration device | 投与器具 | medication_order.v3 at0095。要確認: 投与器具（他候補: 投与デバイス）投与を補助する器具を示す指定案を採用する。 |
| Patient information | 患者への情報 | medication_order.v3 at0105。指定訳を採用。 |
| Dispense instruction | 調剤者への指示 | medication_order.v3 at0106。指定訳を採用。 |
| Monitoring instruction | モニタリングの指示 | medication_order.v3 at0107。指定訳を採用。 |
| Order summary | オーダー要約 | medication_order.v3 at0112。指定訳を採用。 |
| Dispense directions | 調剤の指示 | medication_order.v3 at0129。指定訳を採用。 |
| Maximum amount | 最大量 | medication_order.v3 at0130。指定訳を採用。 |
| Substitution direction | 代替の指示 | medication_order.v3 at0132。要確認: 代替の指示（他候補: 変更の指示）生物学的同等な製品への代替を指し、後発医薬品への変更だけに限定しない。 |
| Priority | 優先度 | medication_order.v3 at0139。指定訳を採用。 |
| Medication details | 薬剤詳細 | medication_order.v3 at0143。指定訳を採用。 |
| Therapeutic intent | 治療意図 | medication_order.v3 at0148。要確認: 治療意図（他候補: 治療目的）用量記録の「目的」と区別し、治療全体の意図を示す。 |
| Total daily effective dose | 1 日実効総用量 | medication_order.v3 at0150。要確認: 1 日実効総用量（他候補: 1 日総用量）目標用量そのものではなく、目標に対する実効用量を表す。 |
| Total daily amount | 1 日総量 | medication_order.v3 at0151。要確認: 1 日総量（他候補: 1 日総用量）at0150の内部で日ごとの量を記録する項目として、指定案を採用する。 |
| Non-substitution reason | 代替不可の理由 | medication_order.v3 at0154。要確認: 代替不可の理由（他候補: 変更不可の理由）「代替の指示」と用語を揃える。 |
| Dispensing start date | 調剤開始日 | medication_order.v3 at0155。指定訳を採用。 |
| Dispensing expiry date | 調剤有効期限 | medication_order.v3 at0161。指定訳を採用。 |
| Override reason | オーバーライドの理由 | medication_order.v3 at0162。指定訳を採用。 |
| Purpose | 目的 | medication_order.v3 at0165。要確認: 目的（他候補: 記録目的）1 日実効総用量を記録する理由であることは説明文で示し、ラベルは指定の「目的」とする。 |
| Permitted | 許可 | medication_order.v3 at0168。要確認: 許可（他候補: 変更可）代替の許可を示す指定案を採用し、国内の処方箋の表現との対応はレビューで確認する。 |
| Not permitted | 不許可 | medication_order.v3 at0169。要確認: 不許可（他候補: 変更不可）代替の不許可を示す指定案を採用し、国内の処方箋の表現との対応はレビューで確認する。 |
| Dispense details | 調剤の詳細 | medication_order.v3 at0170。指定訳を採用。 |
| Overriden safety advice | オーバーライドした安全性警告 | medication_order.v3 at0171。指定訳を採用。 |
| Specific directions description | 用法・用量の個別記述 | medication_order.v3 at0173。要確認: 用法・用量の個別記述（他候補: 用法の個別記述）テンプレートで「用量」「用法」に分けて2回出現させる想定に合わせる。 |
| Dosage justification | 用量の根拠 | medication_order.v3 at0174。指定訳を採用。 |
| Structured dose and timing directions | 構造化された用量・タイミングの指示 | medication_order.v3 at0177。要確認: 構造化された用量・タイミングの指示（他候補: 構造化された用量・投与時期の指示）timing_dailyの服用タイミングとの整合を保つため、タイミングを採用する。 |
| Safety override | 安全性オーバーライド | medication_order.v3 at0178。指定訳を採用。 |
| Clinician guidance | 医療従事者向けの指針 | medication_order.v3 at0179。要確認: 医療従事者向けの指針（他候補: 処方者への申し送り）将来の処方者と調剤者の双方への助言を含むため。 |
| medication | 薬剤 | medication_order.v3。指定訳を採用。 |
| vaccine | ワクチン | medication_order.v3。指定訳を採用。 |
| nutritional product | 栄養製品 | medication_order.v3。指定訳を採用。 |
| therapeutic item / therapeutic goods | 治療用品 | medication_order.v3。指定訳を採用。 |
| over the counter / OTC | 一般用医薬品（OTC） | medication_order.v3。指定訳を採用。 |
| prescription | 処方箋 | medication_order.v3。指定訳を採用。 |
| prescriber / dispenser | 処方者 / 調剤者 | medication_order.v3。指定訳を採用。 |
| prescribing | 処方 | medication_order.v3。指定訳を採用。 |
| administration / dispensing | 投与 / 調剤 | medication_order.v3。指定訳を採用。 |
| drug chart | 投薬指示簿 | medication_order.v3。要確認: 投薬指示簿（他候補: 薬剤投与記録表）drug chartはオーダーを記載する文脈のため、指示簿を採用する。 |
| medication list | 薬剤リスト | medication_order.v3。指定訳を採用。 |
| regimen | レジメン | medication_order.v3。指定訳を採用。 |
| reducing dose | 漸減 | medication_order.v3。指定訳を採用。 |
| titration | 用量調節（漸増） | medication_order.v3。指定訳を採用。 |
| parenteral fluids / parenteral nutrition | 非経口輸液 / 経静脈栄養 | medication_order.v3。指定訳を採用。 |
| intravenous | 静脈内 | medication_order.v3。指定訳を採用。 |
| self-administration | 自己投与 | medication_order.v3。指定訳を採用。 |
| issue (of an order) / endorsement | 発行 / 承認 | medication_order.v3。指定訳を採用。 |
| bioequivalent | 生物学的同等 | medication_order.v3。指定訳を採用。 |
| triple therapy for peptic ulcer | 消化性潰瘍の三剤併用療法 | medication_order.v3。指定訳を採用。 |
| override | オーバーライド | medication_order.v3。指定訳を採用。 |
| dose amount / dose timing / dose direction | 用量 / 服用タイミング / 用量の指示 | medication_order.v3。2026-11-28 決定で「投与タイミング」→「服用タイミング」（at0009 / at0173 comment の 2 か所を置換）。「投与タイミング」は薬を渡した時点とも読めるため、患者側から見た「服用」を採る |
| Dosage / Dose | 用法 / 用量 | 2026-11-28 決定（スプリント C、dosage.v2 の概念名は「用法」）。Dosage は用量とタイミングを合わせた指示、Dose は 1 回の量。例外: medication_order.v3 at0174 Dosage justification＝用量の根拠（description が用量・投与速度の計算根拠を指すため） |
| Timing - daily (concept) / timing (medication) | 服用タイミング（日内） / 服用タイミング | 2026-11-28 決定（スプリント C、timing_daily.v1）。投与タイミングは使わない。服薬に限らない一般語の timing は「タイミング」のまま |
| as required / PRN | 頓用 | 2026-11-28 決定（スプリント C、timing_daily.v1 at0024）。「必要時」は使わない |
| timing | タイミング | medication_order.v3。指定訳を採用。 |
| preparation strength / strength / form (medication) | 製剤の含量 / 含量 / 剤形 | medication_order.v3。薬剤オーダーの文脈で採用。 |
| preparation details | 製剤の詳細 | medication_order.v3。薬剤オーダーの文脈で採用。 |
| nurse practitioner | ナースプラクティショナー | medication_order.v3。薬剤オーダーの文脈で採用。 |
| posology | 用量学 | medication_order.v3。薬剤オーダーの文脈で採用。 |
| generic-based / product-based prescribing | 一般名による処方 / 製品名による処方 | medication_order.v3。薬剤オーダーの文脈で採用。 |
| repeat/refill supply | 反復・リフィル供給 | medication_order.v3。要確認: 反復・リフィル供給（他候補: 繰り返しの供給）各国の再供給制度を含むため、国内のリフィル処方箋に限定しない。 |
| phased dispensing | 段階的な調剤 | medication_order.v3。要確認: 段階的な調剤（他候補: 分割調剤）国内制度の分割調剤に限定しない。 |
| Person name (concept) | 人名 | DEMOGRAPHIC-PARTY_IDENTITY.person_name.v0（0.0.1-alpha、Issue #88）。校正 2026-11-28 で確定（他候補: 氏名、個人の氏名）。at0001 Name＝氏名 と区別し、「構造化された人名」、MML4「人名表現形式」に合わせる |
| full name | フルネーム | person_name.v0 at0010。MML4 fullname に合わせる |
| preferred name (Boolean) | 本人が希望する氏名（ニックネームなど） | person_name.v0 at0008。校正 2026-11-28 で「（ニックネームなど）」を補って確定（他候補: 通称、優先する氏名）。structured_name の preferred name＝通称 は名の種類の例示。ここは「この氏名を本人が選んでいるか」を示すフラグで、法律上の氏名にも付くため通称としない |
| usage interval / usage identifier | 使用期間 / 用途の識別子 | person_name.v0 at0019 / at0020。校正 2026-11-28 で確定（他候補: 用途の有効期間 / 使用識別子）。name usage＝氏名の用途 に従う |
| alternative name representations / alternative representation / representation usage | 氏名の別表記 / 別表記 / 表記の種別 | person_name.v0 at0007 / at0022 / at0021。校正 2026-11-28 で確定（他候補: 氏名の代替表現 / 代替表現 / 表記の用途）。representation＝表記（CR 1013.36.1512 の「表記種別」に合わせる）。漢字・カナ・ローマ字の併記に使う |
| issues of accuracy and privacy | 正確性とプライバシーに関する注意事項 | person_name.v0 at0009。校正 2026-11-28 で確定（他候補: 条件付き使用）。ISO/TS 22220 の Name conditional use flag |
| name usage: reporting / newborn / professional or business / maiden / legal / other name | 氏名の用途：届出用の氏名 / 新生児の氏名 / 職業上または業務上の氏名 / 旧姓 / 法律上の氏名 / その他の氏名 | person_name.v0 at0023〜at0028。校正 2026-11-28 で確定。reporting name は「報告用の氏名」→「届出用の氏名」。legal name の他候補: 戸籍名、本名（国を限定しない表現とした。description は「法律上登録された氏名」）。maiden name は description では「婚姻前に使用していた氏名」 |
| unreliable information / known misspelling / name not to be used / name linkage forbidden by law / special privacy/security requirements / temporary name | 信頼できない情報 / 既知の誤記 / 使用してはならない氏名 / 法律により関連付けが禁止された氏名 / プライバシー・セキュリティ上の特別な要件 / 仮の氏名 | person_name.v0 at0031〜at0036。既知の誤記、法律により関連付けが禁止された氏名は校正 2026-11-28 で確定。仮の氏名も確定（他候補: 一時的な氏名） |
| subject (demographic) | 対象者 | person_name.v0。校正 2026-11-28 で確定。単独の subject。subject of care は「ケア対象者」のまま |
| alias | 別名 | person_name.v0 use。校正 2026-11-28 で確定（他候補: 通称、エイリアス） |
| demographic service | デモグラフィックサービス | person_name.v0 keywords。Demographic Information Model＝デモグラフィック情報モデル に合わせる |
| local codesets / character set | ローカルなコードセット / 文字集合 | person_name.v0 at0007 / at0022 |
| Medication details (concept) / medication component | 薬剤詳細 / 薬剤の構成成分 | medication.v2（2.0.6）。概念名は medication_order.v3 at0143 の SLOT 名と同じ。a medication or component of a medication＝薬剤またはその構成成分 |
| Constituent / Ingredient | 構成成分 / 成分 | medication.v2 at0138 / at0146。要確認: 構成成分（他候補: 構成物質、成分）。medication_order.v3 at0143 description の「構成物質」は校正時に揃える |
| Role: Therapeutic / Adjuvant / Excipient | 役割：有効成分 / 補助剤 / 賦形剤 | medication.v2 at0080 / at0083 / at0084。要確認: 有効成分（他候補: 治療成分）、補助剤（他候補: アジュバント）、賦形剤（他候補: 添加剤） |
| Strength (concentration) / Strength (presentation) / Strength numerator / denominator | 含量（濃度） / 含量（製剤単位） / 含量の分子 / 含量の分母 | medication.v2 at0115 / at0152 / at0153 / at0157。要確認: 括弧書きの訳（他候補: 濃度、含量（比）） |
| Amount / Alternate amount | 量 / 換算量 | medication.v2 at0139 / at0148。要確認: 換算量（他候補: 代替量）。同じ量を別の単位で表した値 |
| Category (medication): Ad-hoc mixture / Single-ingredient product / Multi-ingredient product / Combination product / Ingredient | 区分：用時調製の混合物 / 単一成分製剤 / 複数成分製剤 / 組み合わせ製品 / 成分 | medication.v2 at0142 の値。要確認: 用時調製の混合物、複数成分製剤（他候補: 配合剤）、組み合わせ製品（他候補: コンビネーション製品）。「配合剤」は組み合わせ製品には使わない |
| ad-hoc mixture / extemporaneous | 用時調製の混合物 / 用時調製 | medication.v2。薬剤の調製の文脈に限る。記録の ad hoc の定型（その場で知り得た情報）とは別 |
| Batch ID / Manufacturer / Expiry (medication) | ロット番号 / 製造業者 / 有効期限 | medication.v2 at0150 / at0151 / at0003。要確認: ロット番号（他候補: バッチ ID、製造番号） |
| Structured details (slot) | 構造化された詳細情報 | medication.v2 at0141。Details (slot)＝詳細情報 に従う |
| administrable form / product form | 投与時の剤形 / 製品の剤形 | medication.v2 at0071 comment |
| medicines catalogue / medication terminology / pharmacy stock-control | 医薬品カタログ / 薬剤用語集 / 薬局の在庫管理 | medication.v2 |
| infusion / infusion fluid / mixed pack / preparation | 輸液 / 輸液 / 混合包装 / 調製剤 | medication.v2。medication_order.v3 の preparation＝製剤 とは文脈が異なる（at0138 は調製したもの） |
| Therapeutic direction (concept) / direction | 治療指示 / 指示 | therapeutic_direction.v1（1.4.2）。要確認: 治療指示（他候補: 用法指示）。dosage directions＝用法の指示 |
| Direction sequence / Direction duration | 指示の順序 / 指示の期間 | therapeutic_direction.v1 at0057 / at0066 |
| Indefinite / Indefinite - not to be discontinued | 無期限 / 無期限（中止不可） | therapeutic_direction.v1 at0067 / at0068。service_request の indefinite?＝無期限？ に合わせる |
| Repetition timing | 反復のタイミング | therapeutic_direction.v1 at0090。要確認（他候補: 繰り返しのタイミング）。1 日を超える繰り返し |
| Number of administrations | 投与回数 | therapeutic_direction.v1 at0172。Administrations completed＝完了した投与回数 に合わせる |
| Dosage (slot) | 用法 | therapeutic_direction.v1 at0176。1 日分の用量と服用タイミングの組み合わせ。Dosage＝用法（2026-11-28 決定） |
| Review criterion | 見直し基準 | therapeutic_direction.v1 at0177。要確認（他候補: 再評価基準） |
| dosing event / loading dose / bolus | 投与イベント / 負荷用量 / ボーラス | therapeutic_direction.v1 use |
| IV medication / fluid order / transfusion / dialysis | 静注薬 / 輸液のオーダー / 輸血 / 透析 | therapeutic_direction.v1 use |
| Progress note (concept / element) | 経過記録 | OBSERVATION.progress_note.v1（1.1.2）at0000 / at0004。要確認: 経過記録（他候補: プログレスノート） |
| manually synthesise | 人の手でまとめる | progress_note.v1 purpose / use。要確認（他候補: 手作業で要約する） |
| nursing notes at the end of a shift / daily notes | 勤務交代時の看護記録 / 日々の記録 | progress_note.v1 use。要確認（他候補: 勤務終了時の看護記録） |
| legacy systems | 旧システム | progress_note.v1 use |
| health-related events | 健康に関する出来事 | progress_note.v1。CLUSTER.health_event の health event＝健康イベント とは別（叙述の対象としての出来事） |
| Progress Note (COMPOSITION concept) | 経過記録 | COMPOSITION.progress_note.v0（0.0.1-alpha）。要確認: OBSERVATION.progress_note.v1 と同じ訳（他候補: 経過記録文書） |
| healthcare episode / one-off face-to-face meeting in a clinic | 一連の診療 / 外来での 1 回限りの対面診察 | COMPOSITION.progress_note.v0 use。要確認（他候補: 診療エピソード）。episode of care＝ケアエピソード とは別の文脈訳 |
| nursing shift / liaison between healthcare providers | 看護の勤務帯 / 医療従事者間の連絡 | COMPOSITION.progress_note.v0 use |
| SOAP headings (concept) | SOAP 見出し | SECTION.soap.v0（0.0.1-alpha）。要確認（他候補: SOAP 形式の見出し）。ad hoc heading＝仮見出し に合わせる |
| Subjective (S) / Objective (O) / Assessment (A) / Plan (P) | 主観的情報（S） / 客観的情報（O） / 評価（A） / 計画（P） | SECTION.soap.v0 at0001〜at0004。要確認: 評価（他候補: アセスメント） |
| problem-oriented clinical notes | 問題指向型の診療記録 | SECTION.soap.v0。要確認（他候補: 問題志向型診療記録、POMR） |
| framework and design guidance | 枠組みと設計上の指針 | SECTION.soap.v0 purpose / use。SECTION 系の定型句（枠組みの例）に合わせる |
| history of present illness / relevant medical history / review of system | 現病歴 / 関連する既往歴 / 系統別レビュー | SECTION.soap.v0 at0001。要確認: 系統別レビュー（他候補: システムレビュー、ROS） |
| goals of therapy | 治療目標 | SECTION.soap.v0 at0004 |
| Dosage (concept) / Dosage sequence | 用法 / 用法の順序 | dosage.v2（2.0.3）at0000 / at0164。Dosage＝用法（2026-11-28 決定） |
| Dose (element) / Dose description / Dose formula | 用量 / 用量の説明 / 用量計算式 | dosage.v2 at0144 / at0178 / at0135。Dose＝用量（2026-11-28 決定） |
| Alternate dose | 換算用量 | dosage.v2 at0176。要確認（他候補: 代替用量）。Alternate amount＝換算量 に合わせる |
| Administration rate / Administration duration | 投与速度 / 投与時間 | dosage.v2 at0134 / at0102。要確認: 投与時間（他候補: 投与所要時間）。1 回量を投与するのにかける時間 |
| Daily timing (slot) | 日内の服用タイミング | dosage.v2 at0037。要確認（他候補: 服用タイミング（日内））。Timing - daily＝服用タイミング（日内）を入れる SLOT |
| medication management / unit-dose | 薬剤管理 / 投与単位 | dosage.v2 |
| increasing/tapering dosages | 漸増・漸減の用法 | dosage.v2 at0178 comment。reducing dose＝漸減 に合わせる |
| Frequency / Interval / Specific time (timing) | 頻度 / 間隔 / 特定の時刻 | timing_daily.v1（1.0.2）at0003 / at0014 / at0004 |
| Specific event / Event name / Time offset | 特定のイベント / イベント名 / 時間のずれ | timing_daily.v1 at0039 / at0026 / at0040。要確認: 時間のずれ（他候補: 時間オフセット） |
| Exact timing critical? | 厳密なタイミングが必須 | timing_daily.v1 at0023。要確認（他候補: 時刻厳守）。ラベルに「?」は付けない |
| As required / 'As required' criterion | 頓用 / 頓用の基準 | timing_daily.v1 at0024 / at0025。as required＝頓用（2026-11-28 決定） |
| Timing description | 服用タイミングの説明 | timing_daily.v1 at0027。要確認（他候補: タイミングの説明） |
| On / off cycle / On / Off / Repetitions | 実施・休止サイクル / 実施時間 / 休止時間 / 反復回数 | timing_daily.v1 at0035〜at0038。要確認（他候補: 投与・休薬サイクル）。例がアイスパックで薬剤に限らない |
| therapeutic or diagnostic activity | 治療や診断のための行為 | timing_daily.v1。薬剤の投与に限らない |
| Laboratory test result (concept) / laboratory test | 臨床検査結果 / 臨床検査 | laboratory_test_result.v1（1.2.8）at0000。既存行 laboratory test result＝臨床検査結果 に従う。本文の test / investigation は「検査」 |
| laboratory | 検査室 | laboratory_test_result.v1。要確認（他候補: 検査施設、検査機関）。院内の検査部門と外部の検査会社の両方を含む |
| specimen | 検体 | sprint-D の事前決定。「標本」は使わない。CLUSTER.specimen.v1（#80）の概念名 |
| analyte / analyte result | 検査項目 / 検査項目結果 | laboratory_test_result.v1。要確認（他候補: 分析対象物質、分析物）。sprint-D の事前決定案。「分析物」は使わない |
| panel / group / battery (of analytes) | パネル / グループ / バッテリー | laboratory_test_result.v1 at0005 / at0097 comment。要確認（他候補: 検査セット、検査群） |
| Test name | 検査名 | laboratory_test_result.v1 at0005 |
| Receiving laboratory | 受領検査室 | laboratory_test_result.v1 at0017。要確認（他候補: 受付検査室、受託検査機関）。Receiver＝受領者 に合わせる |
| Overall test status / Overall test status timestamp | 検査全体の状態 / 検査全体の状態の日時 | laboratory_test_result.v1 at0073 / at0075。要確認（他候補: 検査結果の状態、結果状態） |
| overall test status: registered / partial / preliminary / final / amended / corrected / appended / cancelled / entered in error | 登録済み / 部分的 / 暫定 / 最終 / 修正済み / 訂正済み / 追記済み / 中止 / 誤入力 | laboratory_test_result.v1 at0107 / at0037 / at0120 / at0038 / at0040 / at0115 / at0119 / at0074 / at0116。要確認。FHIR DiagnosticReport.status に対応。Preliminary は診断状況では「予備的」だが、検査報告では「暫定」 |
| Diagnostic service category | 診断サービス区分 | laboratory_test_result.v1 at0077。要確認（他候補: 検査部門区分、検査分野）。category＝区分 |
| Conclusion | 結論 | laboratory_test_result.v1 at0057。要確認（他候補: 総合所見、所見の要約） |
| Test diagnosis / Structured test diagnosis | 検査診断 / 構造化された検査診断 | laboratory_test_result.v1 at0098 / at0122。要確認（他候補: 検査による診断） |
| Clinical information provided | 提供された臨床情報 | laboratory_test_result.v1 at0100 |
| Specimen detail (slot) | 検体の詳細情報 | laboratory_test_result.v1 at0065。Details (slot)＝詳細情報 に従う |
| Test result (slot) | 検査結果 | laboratory_test_result.v1 at0097。要確認（他候補: 検査項目結果）。概念名「臨床検査結果」の中の SLOT |
| Test request details / Original test requested name | 検査依頼の詳細情報 / 依頼時の検査名 | laboratory_test_result.v1 at0094 / at0106。要確認: 依頼時の検査名（他候補: 当初依頼された検査名） |
| Requester order identifier / Receiver order identifier | 依頼者オーダー識別子 / 受領者オーダー識別子 | laboratory_test_result.v1 at0062 / at0063。service_request.v1 と同じ |
| Laboratory internal identifier | 検査室内部識別子 | laboratory_test_result.v1 at0068。要確認（他候補: 検査室内識別子） |
| Testing details (slot) / Test method | 検査実施の詳細情報 / 検査方法 | laboratory_test_result.v1 at0110 / at0121。要確認（他候補: 検査の詳細情報 / 測定法） |
| Point-of-care test / point of care | 臨床現場即時検査（POCT） / 診療現場 | laboratory_test_result.v1 at0111。要確認（他候補: POCT、ポイントオブケア検査） |
| Structured confounding factors (slot) | 構造化された交絡因子 | laboratory_test_result.v1 at0114。confounding factors＝交絡因子 に従う |
| Laboratory Information System (LIS) | 検査情報システム（LIS） | laboratory_test_result.v1 |
| reflex test | リフレックス検査 | laboratory_test_result.v1 use。要確認（他候補: 反射検査、追加自動検査） |
| synoptic report | シノプティックレポート | laboratory_test_result.v1 misuse。要確認（他候補: 定型項目による報告書） |
| autopsy / forensic report | 剖検報告書 / 法医学報告書 | laboratory_test_result.v1 misuse |
| biochemistry / haematology / immunology / microbiology / anatomical pathology / transfusion services | 生化学 / 血液学 / 免疫学 / 微生物学 / 解剖病理学 / 輸血部門 | laboratory_test_result.v1 use。要確認: 解剖病理学（他候補: 病理診断、病理学）。pathological diagnosis＝病理診断 とは別 |
| full blood count / microscopy / immunohistochemistry / electron microscopy | 全血球計算 / 光学顕微鏡検査 / 免疫組織化学 / 電子顕微鏡検査 | laboratory_test_result.v1 use |
| responsible pathologist | 担当の病理医 | laboratory_test_result.v1 at0040 / at0115。要確認（他候補: 担当の臨床検査医、検査責任者） |
| Sampling conditions / Specimen quality / Specimen identifier (CLUSTER.specimen) | 採取条件 / 検体の品質 / 検体識別子 | laboratory_test_result.v1 が旧称で参照する CLUSTER.specimen.v1 のノード。specimen.v1（1.1.3）の現行名は Sampling context＝採取条件、Specimen quality issue＝検体の品質の問題、Laboratory specimen identifier＝検査室検体識別子（#80 で対応を確認） |
| sample haemolysed / prolonged use of tourniquet / fasting | 検体の溶血 / 駆血帯の長時間使用 / 空腹時 | laboratory_test_result.v1 use / at0113 comment |
| Laboratory analyte result (concept) / Analyte result (element) | 検査項目結果 / 検査項目の結果 | laboratory_test_analyte.v1（1.2.3）at0000 / at0001。要確認（他候補: 結果値）。概念名と区別するため element は「の」を入れる |
| Analyte name | 検査項目名 | laboratory_test_analyte.v1 at0024 |
| reference range / normal range | 基準範囲 / 正常範囲 | laboratory_test_analyte.v1。sprint-D の事前決定（JCCLS の「基準範囲」） |
| Reference range guidance | 基準範囲に関する補足 | laboratory_test_analyte.v1 at0004。要確認（他候補: 基準範囲のガイダンス） |
| Result status / Result status time | 結果状態 / 結果状態の日時 | laboratory_test_analyte.v1 at0005 / at0006。要確認（他候補: 結果の状態）。値は検査全体の状態と同じ |
| Analyte result detail (slot) | 検査項目結果の詳細情報 | laboratory_test_analyte.v1 at0014。Details (slot)＝詳細情報 に従う。laboratory_test_result.v1 at0017 comment からも参照 |
| Validation time / medical validation | 検証日時 / 医学的検証 | laboratory_test_analyte.v1 at0025。要確認（他候補: 承認日時）。verified も「検証」 |
| Analyte result sequence | 検査項目結果の順序 | laboratory_test_analyte.v1 at0027。要確認（他候補: 表示順） |
| Analysis performed time | 分析実施日時 | laboratory_test_analyte.v1 at0031。要確認（他候補: 測定日時） |
| Accredited | 認定の有無 | laboratory_test_analyte.v1 at0032。要確認（他候補: 認定済み）。Boolean のラベル |
| clinical pathology testing / medical biochemistry / transfusion medicine | 臨床病理検査 / 医学生化学 / 輸血医学 | laboratory_test_analyte.v1 purpose / use。要確認: 臨床病理検査（他候補: 検体検査） |
| ancillary test / flow cytometry / profile | 補助検査 / フローサイトメトリー / プロファイル | laboratory_test_analyte.v1 use。要確認: 補助検査（他候補: 付随検査） |
| macroscopic / microscopic findings / microbiological culture | 肉眼所見 / 顕微鏡所見 / 微生物培養 | laboratory_test_analyte.v1 use / misuse |
| jurisdiction | 国や地域 | laboratory_test_analyte.v1 at0025 comment。要確認（他候補: 法域） |
| hl7v2_mapping / fhir_mapping (term fields) | （原文どおり） | 訳さない。source と同じく tools が原文をそのまま ja に写す（2026-12-05） |
| Specimen (concept) / sample | 検体 / 検体（定義文では 試料） | specimen.v1（1.1.3）at0000。要確認: physical sample＝物理的な試料（他候補: サンプル）。水質試料など個人に由来しないものも「試料」 |
| collection (specimen) / collector | 採取 / 採取者 | specimen.v1。個人から検体を得る行為。輸送は含まない |
| Laboratory specimen identifier / Parent specimen identifier / External identifier | 検査室検体識別子 / 親検体識別子 / 外部識別子 | specimen.v1 at0001 / at0003 / at0088。要確認（他候補: 検体番号 / 分割元検体の識別子）。Accession Identifier＝受付番号（Accession Identifier） |
| Hazard warning | 危険性の警告 | specimen.v1 at0005。要確認（他候補: ハザード警告） |
| Collection method / Collection date/time / Collection description / Collection setting | 採取方法 / 採取日時 / 採取の説明 / 採取環境 | specimen.v1 at0007 / at0015 / at0079 / at0067。要確認: 採取環境（他候補: 採取場所） |
| Sampling context | 採取条件 | specimen.v1 at0008。要確認（他候補: 採取時の状況） |
| Source site / Structured source site | 採取部位 / 構造化された採取部位 | specimen.v1 at0087 / at0013。要確認（他候補: 由来部位） |
| Physical properties | 物理的特性 | specimen.v1 at0027 |
| Specimen type | 検体の種類 | specimen.v1 at0029。要確認（他候補: 検体種別、検体材料） |
| Date/time received | 受領日時 | specimen.v1 at0034。要確認（他候補: 受付日時） |
| Adequacy for testing: satisfactory / unsatisfactory - analysed / unsatisfactory - not analysed | 検査への適否：適切 / 不適切（分析済み） / 不適切（未分析） | specimen.v1 at0041 / at0062〜at0064。要確認（他候補: 検査適性、良好 / 不良） |
| Specimen quality issue: haemolysed / lipaemic / icteric / clotted / incorrect additive / insufficient amount / handling error / age / technical failure / incorrectly labelled | 検体の品質の問題：溶血 / 乳び / 黄疸 / 凝固 / 添加剤の誤り / 量不足 / 取り扱いの誤り / 経時劣化 / 技術的な不具合 / ラベルの誤り | specimen.v1 at0042 の値。要確認: 乳び（他候補: 脂血）、黄疸（他候補: ビリルビン血）、経時劣化（他候補: 採取後の時間経過） |
| Specimen collector identifier / Specimen collector details | 検体採取者識別子 / 検体採取者の詳細情報 | specimen.v1 at0070 / at0071。要確認: 仮訳「検体採取者の詳細」を Details (slot)＝詳細情報 に揃えて変更 |
| Number of containers / Number of fragments | 容器数 / 組織片の数 | specimen.v1 at0080 / at0099 |
| Processing details / Container details / Transport details / Storage details (slots) | 処理の詳細情報 / 容器の詳細情報 / 輸送の詳細情報 / 保管の詳細情報 | specimen.v1 at0068 / at0085 / at0093 / at0100。Details (slot)＝詳細情報 に従う。preparation＝前処理 |
| Digital representation (slot) | デジタル表現 | specimen.v1 at0096。Multimedia representation＝マルチメディア表現 に合わせる |
| Specimen description / Specimen label | 検体の説明 / 検体ラベル | specimen.v1 at0097 / at0098。要確認: 検体ラベル（他候補: 検体の名称） |
| Specimen container / Specimen preparation / Specimen transport / Container identifier | 検体容器 / 検体の前処理 / 検体の輸送 / 容器識別子 | specimen.v1 use, at0001 comment。未訳 archetype の概念名・ノード名の仮訳 |
| venepuncture / resection / needle biopsy / staining / fixation | 静脈穿刺 / 切除 / 針生検 / 染色 / 固定 | specimen.v1 |
| vacuum vial / tissue cassette / histology slide / paraffin wax block / transport medium / preservative | 真空採血管 / 組織カセット / 組織スライド標本 / パラフィンブロック / 輸送培地 / 保存剤 | specimen.v1 |
| biohazard / nerve agent | バイオハザード / 神経剤 | specimen.v1 at0005 |
| interaction, contact or care event | 対話、受診、またはケアイベント | COMPOSITION.encounter.v1（1.0.12）purpose / use / at0000。校正 2026-12-18 で確定（「やり取り」→「対話」。ケアイベントはそのまま）。contact＝受診 に従う |
| generic document-level container / document level details | 文書レベルの汎用コンテナ / 文書レベルの詳細情報 | COMPOSITION.encounter.v1 use / purpose。校正 2026-12-18 で確定 |
| modality (of contact) | 実施形態 | COMPOSITION.encounter.v1 use。対面・電話・電子的な媒体の別。校正 2026-12-18 で確定。media_file の modality＝撮影法 とは別 |
| Sections/Content component / Context component | Sections/Content コンポーネント / Context コンポーネント | COMPOSITION の構成要素名として英字のまま。The main Sections/Content component has been deliberately left unconstrained＝主要部である Sections/Content コンポーネントには、意図的に制約を設けていない（COMPOSITION 系の定型） |
| clinic visit / nursing observation / telemedicine consultation | 外来受診 / 看護観察 / 遠隔医療による診察 | COMPOSITION.encounter.v1 use。校正 2026-12-18 で確定 |
| medication summary | 処方要約 | COMPOSITION.encounter.v1 misuse。校正 2026-12-18 で「薬剤サマリー」→「処方要約」。未訳 archetype の概念名の仮訳 |
| face-to-face or remote interaction | 直接の対話でも、遠隔での対話でもよい | COMPOSITION.encounter.v1 purpose。校正 2026-12-18。face-to-face は通常「対面」（受診は、対面のほか…／対面診察）。「対話」と並ぶときは重複を避けて「直接の」 |
| Generic container archetype / carry information | 汎用のコンテナarchetype / 情報を格納する | COMPOSITION.report.v1（1.3.1）purpose / use。校正 2026-12-23 で確定（carry は「収める」→「格納する」）。report-result.v1 にも波及 |
| specialised archetype (for a specific report type) | 特殊化したarchetype | COMPOSITION.report.v1 use。校正 2026-12-23 で確定 |
| response to a request for information / outcome of testing / activities that have been performed | 情報提供依頼への回答 / 検査結果 / 実施した診療行為 | COMPOSITION.report.v1 use。校正 2026-12-23 で確定（「の」を減らし、activities＝診療行為） |
| Report ID | 報告書 ID | COMPOSITION.report.v1 at0002。校正 2026-12-23 で確定。原文が ID なので「ID」 |
| Status (report) | 状態 | COMPOSITION.report.v1 at0005。校正 2026-12-23 で確定。status (qualifier slot)＝状態 に合わせる。Multiple instances are allowed＝複数回の出現を許容する |
| different aspects or categories (of status) | 異なる観点や区分 | COMPOSITION.report.v1 at0005 comment。校正 2026-12-23 で「側面」→「観点」。media_file の aspect＝観察方向 とは別の語義。他 archetype の「側面」（problem_diagnosis、symptom_sign、social_summary、medication_order など校正済みの文）は変えない |
| narrative statement / diagnostic report | 叙述的な記載 / 診断報告書 | COMPOSITION.report.v1 at0007。校正 2026-12-23 で確定 |
| cancellation / recommended time frame for action / repeat the investigation | 中止 / 対応の推奨時期 / 再検査 | COMPOSITION.report.v1 at0007 comment。校正 2026-12-23 で確定。cancelled＝中止 に合わせる |
| test or assessment (result report) | 検査または評価 | COMPOSITION.report-result.v1（1.1.0）。校正 2026-12-23 で確定。Assessment (A)＝評価 に合わせる |
| specimen-related / time-related (test results) | 検体に関連する / 特定の時点に関連した | COMPOSITION.report-result.v1 use。校正 2026-12-23（time-related は「時間に関連する」→「特定の時点に関連した」。結果が検体ではなく実施時点にひもづく意。「時系列」とはしない） |
| stand-alone test / group of related results | 単独の検査 / 関連する一群の結果 | COMPOSITION.report-result.v1 use |
| ECG result / audiogram hearing assessment | 心電図の結果 / オージオグラムによる聴力評価 | COMPOSITION.report-result.v1 use。校正 2026-12-23 で確定 |
| consultation note / emergency consultation / Glasgow coma scale | 診察記録 / 救急診察 / グラスゴー・コーマ・スケール | COMPOSITION.report-result.v1 misuse。校正 2026-12-23 で確定。clinical consultation＝診察 に従う。原文の誤記 COMPOSITION.encouter は訳文では COMPOSITION.encounter に直す |
| height / body length (length) | 身長 / 身長（臥位） | OBSERVATION.height.v2（2.1.1）。要確認（他候補: 体長）。height or body length＝身長（立位または臥位）。日本語では乳児の臥位での測定値も「身長」と呼ぶ。birth length＝出生時身長 |
| crown of head to sole of foot | 頭頂から足底まで | OBSERVATION.height.v2 purpose / at0000 / at0004 |
| measured / approximated (approximation) | 実測値 / 概算値 | OBSERVATION.height.v2 purpose / use。要確認（他候補: 推定値） |
| adjusted height / adjusted weight | 補正身長 / 補正体重 | OBSERVATION.height.v2 misuse、body_mass_index.v2 use。要確認（他候補: 調整身長 / 調整体重） |
| growth or loss of height / growth velocity / shrinkage | 身長の伸びや短縮 / 成長速度 / 身長の縮み | OBSERVATION.height.v2 use / misuse / keywords |
| interval event / mathematical function | 期間イベント / 数学関数 | OBSERVATION.height.v2 use。Any event の description（時点または期間のイベント）に合わせる |
| Position (state) / Standing / Lying | 体位 / 立位 / 臥位 | OBSERVATION.height.v2 at0014 / at0016 / at0020。blood_pressure.v2 の既存 ja に合わせる |
| Birth (event) | 出生時 | OBSERVATION.height.v2 at0021。要確認（他候補: 生下時。body_weight.v2 の既存 ja は「生下時」） |
| contractures / amputation / uncooperative child | 拘縮 / 切断 / 協力が得られない小児 | OBSERVATION.height.v2 misuse / at0019 comment / use |
| Narrative description of any issues or factors that may impact on the measurement | 測定に影響する可能性のある問題や要因についての叙述的な説明 | Confounding factors の description の定型（height.v2 at0019、body_mass_index.v2 at0011） |
| Body Mass Index (BMI) / body mass index | 体格指数（BMI） / BMI | OBSERVATION.body_mass_index.v2（2.1.0）。要確認（他候補: BMI、ボディマス指数）。概念名のみ「体格指数（BMI）」、本文と at0004 は「BMI」 |
| Method (of entering) / Automatic entry / Direct entry | 入力方法 / 自動入力 / 直接入力 | OBSERVATION.body_mass_index.v2 at0006 / at0007 / at0008。要確認（Method の他候補: 方法） |
| Formula | 計算式 | OBSERVATION.body_mass_index.v2 at0010。Dose formula＝用量計算式 に合わせる |
| Clinical interpretation | 臨床的解釈 | OBSERVATION.body_mass_index.v2 at0013。要確認（他候補: 臨床的判定）。underweight / normal / overweight / obese＝低体重 / 正常 / 過体重 / 肥満 |
| percentiles / age-related reference charts / amputees | パーセンタイル / 年齢別の基準チャート / 切断者 | OBSERVATION.body_mass_index.v2 misuse / use。要確認（他候補: 年齢別の成長曲線） |
| anorexia / bulimia / malnutrition / failure to thrive / Quetelet | 拒食症 / 過食症 / 栄養不良 / 成長障害 / ケトレー | OBSERVATION.body_mass_index.v2 keywords。要確認（他候補: 神経性やせ症、発育不全） |
| Respiration (concept) / spontaneous breathing / respirations | 呼吸 / 自発呼吸 / 呼吸 | OBSERVATION.respiration.v2（2.0.12）。Rate＝呼吸数（要確認。画面ラベルとして概念を補う） |
| Regularity / Regular / Irregular (breathing) | 規則性 / 規則的 / 不規則 | respiration.v2 at0005〜at0007。要確認（他候補: 整 / 不整。pulse.v2 の翻訳時に揃えるか検討） |
| Depth: Normal / Shallow / Deep / Variable | 深さ：正常 / 浅い / 深い / 不定 | respiration.v2 at0016〜at0019、at0025。要確認: 不定（他候補: 変動あり） |
| Presence / Present / Not detected | 有無 / あり / 検出されず | respiration.v2 at0062〜at0064。要確認（他候補: 存在、確認できず） |
| Body position: Standing/upright / Sitting / Reclining / Lying / Prone | 体位：立位 / 座位 / 半座位 / 仰臥位 / 腹臥位 | respiration.v2 at0065〜at0069、at0071。要確認: Reclining＝半座位（blood_pressure.v2 の既存 ja は斜位）、Lying＝仰臥位（on their back。height.v2 / blood_pressure.v2 は臥位） |
| Exertion / level of exertion | 労作 / 労作の程度 | respiration.v2 at0037。blood_pressure.v2 の既存 ja に合わせる。要確認（他候補: 運動負荷） |
| Inspired oxygen | 吸入酸素 | respiration.v2 at0055。要確認（他候補: 吸入酸素濃度）。oxygen flow rate＝酸素流量 |
| Clinical description | 臨床的記述 | respiration.v2 at0024。要確認（他候補: 臨床的な説明）。Clinical interpretation＝臨床的解釈 と対 |
| respiratory distress / accessory muscles / apnoea / assisted ventilation | 呼吸窮迫 / 呼吸補助筋 / 無呼吸 / 補助換気 | respiration.v2。要確認: 呼吸窮迫（他候補: 呼吸困難） |
| stridor / sighing / grunting / groaning / gasping | 吸気性喘鳴（ストライダー） / ため息 / 呻吟 / うめき / あえぎ | respiration.v2 at0024 comment。要確認 |
| Kussmaul's respiration / Cheyne-Stokes respiration / tracheostomy | クスマウル呼吸 / チェーン・ストークス呼吸 / 気管切開 | respiration.v2 at0009 / at0056 comment |
| incidental factors (confounding) | 偶発的な要因 | respiration.v2 at0056。要確認（他候補: 付随的な要因） |
| Pulse oximetry (concept) / pulse CO-oximetry / oximeter | パルスオキシメトリ / パルスCOオキシメトリ / オキシメータ | OBSERVATION.pulse_oximetry.v1（1.1.6）。校正 2026-12-26 で確定（CO の前後に空白を入れない）。オキシメトリ＝測定方法、オキシメータ＝測定装置 |
| SpO₂ / SpOC / SpCO / SpMet | SpO₂ / SpOC / SpCO / SpMet | pulse_oximetry.v1 at0006 / at0044〜at0046。記号は英字のまま。oxygen saturation＝酸素飽和度、oxygen content＝酸素含量 |
| oxyhaemoglobin / deoxyhaemoglobin / carboxyhaemoglobin / methaemoglobin | 酸素化ヘモグロビン / 脱酸素化ヘモグロビン / 一酸化炭素ヘモグロビン / メトヘモグロビン | pulse_oximetry.v1。校正 2026-12-26 で確定（旧: カルボキシヘモグロビン。keywords には検索用に両方入れる） |
| Sensor site / Oximetry device | センサー装着部位 / オキシメータ | pulse_oximetry.v1 at0009 / at0018。校正 2026-12-26 で確定（旧: オキシメトリ機器。オキシメトリに用いる装置＝オキシメータ）。index finger / earlobe＝示指 / 耳朶 |
| Waveform / Multimedia image (slots) | 波形 / マルチメディア画像 | pulse_oximetry.v1 at0054 / at0060。Multimedia representation＝マルチメディア表現 と区別する。校正 2026-12-26 で確定 |
| Interpretation | 解釈 | pulse_oximetry.v1 at0058。校正 2026-12-26 で確定。Clinical interpretation＝臨床的解釈 と区別する |
| Pre/post-ductal / Pre-ductal / Post-ductal / patent ductus arteriosus | 動脈管前後 / 動脈管前 / 動脈管後 / 動脈管開存症 | pulse_oximetry.v1 at0061〜at0063。校正 2026-12-26 で確定（旧: 動脈管前・後）。Indeterminate＝判定不能 |
| blood gas / transcutaneous / end-tidal CO₂ / cerebral oximetry / plethysmography | 血液ガス / 経皮 / 呼気終末 CO₂ / 脳オキシメトリ / プレチスモグラフィ | pulse_oximetry.v1 misuse。要確認（他候補: 容積脈波記録）。invasive / non-invasive＝侵襲的 / 非侵襲的 |
| hypoxaemia / poor perfusion / motion / peripheral hypothermia / sedation | 低酸素血症 / 灌流不全 / 体動 / 末梢の低体温 / 鎮静 | pulse_oximetry.v1 at0016 / at0058 comment。校正 2026-12-26 で確定（旧: 灌流不良） |
| Pulse/Heart beat (concept) / pulse rate / heart rate | 脈拍/心拍 / 脈拍数 / 心拍数 | OBSERVATION.pulse.v2（2.0.9）。Rate＝脈拍数/心拍数（要確認。画面ラベルとして概念を補う） |
| Regular / Irregular / Regularly irregular / Irregularly irregular / Irregular type (pulse) | 整 / 不整 / 規則的な不整 / 不規則な不整 / 不整の種類 | pulse.v2 at0005〜at0008、at1028、at1055。要確認（他候補: 規則的 / 不規則）。脈拍の慣用に合わせ、respiration.v2 とは訳し分ける |
| pulse deficit / target heart rate / fetal heart rate | 脈拍欠損 / 目標心拍数 / 胎児心拍数 | pulse.v2 use / misuse。脈拍欠損は要確認（他候補: 脈拍欠落） |
| apex beat / murmurs and bruits / auscultatory findings | 心尖拍動 / 心雑音や血管雑音 / 聴診所見 | pulse.v2 misuse。要確認 |
| full / thready / bounding / slow rising / collapsing (pulse) | 充実した脈 / 糸様脈 / 反跳脈 / 遅脈 / 虚脱脈 | pulse.v2 at1030 comment。要確認。遅脈（立ち上がりが遅い）は徐脈（bradycardia）と区別する |
| bradycardia / extrasystoles / sinus rhythm / atrial fibrillation | 徐脈 / 期外収縮 / 洞調律 / 心房細動 | pulse.v2 at0008 / at1023 |
| Method: Palpation / Auscultation / Automatic, non-invasive / Automatic, invasive | 方法：触診 / 聴診 / 自動（非侵襲） / 自動（侵襲） | pulse.v2 at1019、at1032〜at1034、at1050。自動の 2 つは要確認 |
| radial / carotid / femoral / brachial artery - left / right | 橈骨動脈 / 頸動脈 / 大腿動脈 / 上腕動脈（左 / 右） | pulse.v2 at1038〜at1049 |
| Body site (pulse) / Finger / Toe | 測定部位 / 手指 / 足趾 | pulse.v2 at1037 / at1047 / at1054。要確認（他候補: 身体部位 / 指 / 足指） |
| concern / health issue thread | 懸念点 / 健康上の問題の経過 | SECTION.problem_list.v0 at0001。校正 2026-12-25 で確定（旧: 懸念。他候補: 懸念事項、臨床的問題）。リストの項目を指す名詞としては「懸念点」。「臨床的問題」は並列する problem＝プロブレム と紛れるので採らない。patient concerns＝患者の懸念（service_request.v1）、文中の一般的な concerns＝懸念事項（problem_diagnosis.v1 purpose）はそのまま。health issues＝健康上の問題 に合わせる |
| positive statement (about presence) / positive statement (about exclusion / no information), positive exclusion | 〜があることを肯定的に述べる記述 / 〜が除外されること・情報がないことを明示的に述べる記述 | problem_list.v2 / problem_list.v0、problem_diagnosis.v1 misuse。校正 2026-12-25 で確定。positive の訳は前に来る語で変える。存在は「肯定的に」でよいが、除外や情報なしを「肯定」するのは日本語として矛盾するので「明示的に」（旧: ないことを肯定的に述べる記述、除外する旨を肯定的に記述） |
| Exclusion statement / Absent information (slots) | 除外の記述 / 欠落情報 | SECTION.problem_list.v0 at0003 / at0004。EVALUATION.exclusion_global / EVALUATION.absence が入る。校正 2026-12-25 で確定（旧: 情報なし）。absence of any information＝情報の欠落 と対応。記録例の "No information available …" は「…に関する情報なし」 |
| Procedures (slot) | 処置 | SECTION.problem_list.v0 at0002。procedure＝処置 に従う。ACTION.procedure が入る。校正 2026-12-25 で確定 |
| curated (by a clinician) | （医療従事者が）精査して管理する | problem_list.v0 / problem_list.v2 use。校正 2026-12-25 で確定（旧: 吟味して管理） |

## アーキタイプ別の確定訳（概念名）

| Archetype | at0000 text | 備考 |
|---|---|---|
| openEHR-EHR-COMPOSITION.request.v1 | 診療依頼書 | 校正済み（2026-09-20）。候補：依頼書／サービス依頼。国内の「診療情報提供書」とは区別 |
| openEHR-EHR-COMPOSITION.problem_list.v2 (2.0.2) | プロブレムリスト | Issue #84。校正 2026-12-25。at0008 Extension は request.v1 と同文 |
| openEHR-EHR-EVALUATION.reason_for_encounter.v1 | 受診理由 | 校正済み（2026-09-20）。at0002 受診区分、at0004 受診時のプロブレム（主訴を同義語として明記） |
| openEHR-EHR-SECTION.referral_details.v0 | 紹介状の詳細情報 | 校正済み（2026-09-20）。at0001 紹介依頼、at0002 詳細情報 |
| openEHR-EHR-INSTRUCTION.service_request.v1 (1.1.2) | サービス依頼 | 校正済み（2026-09-20）。緊急度の値：緊急／至急／通常 |
| openEHR-EHR-EVALUATION.problem_diagnosis.v1 (1.7.4) | プロブレム・診断 | 校正済み（2026-09-10、再レビュー分 2026-09-20 確認）。重症度 軽症／中等症／重症、診断確度 疑い／推定／確定、at0046 状態 |
| openEHR-EHR-CLUSTER.problem_qualifier.v2 (2.1.1) | プロブレム・診断の修飾子 | 校正済み（2026-09-20）。EVALUATION.problem_diagnosis の「状態」スロット用。値セットは共通語表の各行を参照 |
| openEHR-EHR-OBSERVATION.story.v1 (1.3.3) | 病歴 | 校正済み（2026-09-11、再レビュー分 2026-09-20 確認）。at0004 病歴の記述、at0006 構造化された詳細記録、at0002 任意のイベント |
| openEHR-EHR-EVALUATION.clinical_synopsis.v1 (1.0.5) | 臨床要約 | 校正済み（2026-09-13、再レビュー分 2026-09-20 確認）。at0002 要約 |
| openEHR-EHR-SECTION.adhoc.v1 (1.0.12) | 仮見出し | 校正済み（2026-09-13）。use の例：「仮見出し」→「診察所見」 |
| openEHR-EHR-CLUSTER.symptom_sign.v2 (2.1.4) | 症状・徴候 | 校正済み（2026-09-20）。story.v1 のスロット。エピソード区分・発症区分・重症度・進行状況の値は problem_qualifier / problem_diagnosis と同じ |
| openEHR-EHR-CLUSTER.structured_name.v1 (1.0.3) | 構造化された人名 | 校正済み（2026-09-20）。at0001 敬称、at0002 名、at0005 姓、at0006 接尾辞。ふりがなは comment の例示（テンプレートで CLUSTER を 2 回占有） |
| openEHR-EHR-CLUSTER.person.v1 (1.0.5) | 人 | 校正済み（2026-09-19）。at0001 氏名、at0002 構造化された人名、at0003 識別子、at0004 役割、at0006 電子的な連絡先、at0007 組織、at0008 追加の詳細情報、at0011 ラベル（識別用の説明） |
| openEHR-EHR-CLUSTER.address.v1 (1.1.3) | 住所 | 校正済み（2026-09-20）。at0001 住所行、at0002 市区町村、at0003 地区／郡、at0004 都道府県／州、at0005 郵便番号、at0020 構造化された住所表記（校正 2026-09-20）。日本の対応物は comment の例示 |
| openEHR-EHR-CLUSTER.electronic_communication.v1 (1.0.4) | 電子的な連絡先 | 校正済み（2026-09-19、再レビュー分 2026-09-20 確認）。at0001 種別、at0002 値、at0003 用途、at0006 固定電話、at0013 追加の詳細情報 |
| openEHR-EHR-CLUSTER.organisation.v1 (1.0.4) | 組織 | 校正済み（2026-09-19、再レビュー分 2026-09-20 確認）。医療機関に限らず企業・団体・部門・ケアチーム等を含む。at0001 名称、at0002 連絡担当者、at0021 親組織 |
| openEHR-EHR-CLUSTER.media_file.v1 (1.0.6) | メディアファイル | 校正済み（2026-09-19）。概念名は Issue #11 の訳語案。at0001 コンテンツ、at0002 コンテンツ名、at0004 作成日時、at0011 作成機器、at0012 作成者（全ノード確定 2026-09-20） |
| openEHR-EHR-OBSERVATION.body_temperature.v2 (2.1.10) | 体温 | 差分翻訳（2026-09-20、Issue #46）、校正済み（2026-09-22。既存訳も計測→測定に統一、側頭部、前額部、鼠径溝）。CKM 既存 ja の未訳 12 項目（at0021 / at0059 description、at0060 こめかみ、at0061 額、at0064 構造化された計測部位、at0066 交絡因子、at0062 Extension の description / comment）のみ追加。既存訳は変更なし |
| openEHR-EHR-OBSERVATION.body_weight.v2 (2.1.12) | 体重 | 差分翻訳（2026-09-20、Issue #47）。校正済み（2026-09-23、変更なし）。未訳は内部構造ノード名 4 つ（at0001 Simple、at0002 history、at0008 state structure、at0015 protocol structure）のみで英字のまま。既存訳は変更なし（既存の at0027 Extension＝拡張領域 は規則と異なるが本 PR では触らない） |
| openEHR-EHR-OBSERVATION.blood_pressure.v2 (2.0.16) | 血圧 | 差分翻訳（2026-09-20、Issue #48）。校正済み（2026-09-23。既存訳の use / misuse / at0008 を修正）。未訳は内部構造ノード名 at0007 state structure のみで英字のまま。既存訳は変更なし（既存の at0001 History＝履歴 は規則と異なるが本 PR では触らない） |
| openEHR-EHR-CLUSTER.anatomical_location.v1 (1.5.1) | 解剖学的部位 | Issue #59。校正済み（2026-09-23。面、付属器、左右両側）。概念名は指定訳。方向・基準線などの要確認事項は共通語表と work/fill.rb の NOTES を参照 |
| openEHR-EHR-EVALUATION.social_summary.v1 (1.1.1) | 生活歴要約 | Issue #44。校正済み（2026-09-25。社会歴要約→生活歴要約、社会的状況→生活状況、喫煙）。at0002 要約、at0003 詳細情報、at0006 最終更新日 |
| openEHR-EHR-EVALUATION.adverse_reaction_risk.v2 (2.0.2) | 有害反応リスク | Issue #41。校正済み（2026-09-25。括弧書きなしで確定。at0101 重症度、at0063 検証状態、at0117 反応が起きた直近の日時、at0133 反応が最初に起きた日時） |
| openEHR-EHR-CLUSTER.adverse_reaction_event.v1 (1.0.2) | 有害反応イベント | Issue #42。校正済み（2026-10-13。at0014 comment 重症度分類、媒体による表現）。adverse_reaction_risk.v2 の「反応イベントの要約」SLOT に入る。at0001 特定の物質、at0002 確度、at0006 症状、at0010 反応の重症度、at0015 初回曝露日時、at0020 臨床的対応の説明、at0023 情報源 |
| openEHR-EHR-INSTRUCTION.medication_order.v3 (3.2.1) | 薬剤オーダー | Issue #66。要確認（他候補：処方オーダー）。画面ラベル：at0070 薬剤名、at0009 用法・用量の記述、at0173 用法・用量の個別記述、at0012 オーダー開始日時、at0018 臨床的適応、at0167 コメント。 |
| openEHR-EHR-EVALUATION.infectious_disease_summary.v0 (0.0.1-alpha) | 感染症要約 | Issue #45。DRAFT・en のみ。校正済み（2026-11-28。at0047 既往感染→感染の既往。at0003 comment の例示と at0050 根拠なし は要確認のまま）。CKM へアップロード済み（2026-11-28、docs/decisions-ja.md。at0047 の変更も同日に再アップロード済み）。at0002 感染症、at0003 免疫状態、at0047 感染の既往、at0046 根拠 |
| openEHR-DEMOGRAPHIC-PARTY_IDENTITY.person_name.v0 (0.0.1-alpha) | 人名 | Issue #88。校正済み（2026-11-28。at0008 本人が希望する氏名（ニックネームなど）、at0023 届出用の氏名）。初の DEMOGRAPHIC 側 archetype。at0001 氏名、at0002 名、at0003 姓、at0004 敬称、at0005 接尾辞、at0007 氏名の別表記、at0008 本人が希望する氏名（ニックネームなど）、at0010 フルネーム、at0019 使用期間、at0020 用途の識別子 |
| openEHR-EHR-CLUSTER.medication.v2 (2.0.6) | 薬剤詳細 | Issue #67。medication_order.v3 / ACTION.medication の「薬剤詳細」SLOT に入る。at0132 名称、at0071 剤形、at0142 区分、at0115 含量（濃度）、at0152 含量（製剤単位）、at0139 量、at0148 換算量、at0127 役割、at0133 説明、at0138 構成成分、at0141 構造化された詳細情報、at0150 ロット番号、at0151 製造業者、at0003 有効期限。要確認 12 行は未校正 |
| openEHR-EHR-CLUSTER.therapeutic_direction.v1 (1.4.2) | 治療指示 | Issue #68。medication_order.v3 の「構造化された用量・タイミングの指示」SLOT に入る。at0057 指示の順序、at0066 指示の期間、at0172 投与回数、at0176 用法、at0090 反復のタイミング、at0177 見直し基準、at0178 オーダー開始日時、at0179 オーダー終了日時、at0156 追加の詳細情報。要確認 6 行は未校正 |
| openEHR-EHR-OBSERVATION.progress_note.v1 (1.1.2) | 経過記録 | Issue #96（対象 #40、2026-11-29 追加）。at0004 経過記録。要確認 3 行は未校正 |
| openEHR-EHR-COMPOSITION.progress_note.v0 (0.0.1-alpha) | 経過記録 | Issue #98（対象 #41、2026-11-29 追加）。DRAFT。要確認 2 行は未校正 |
| openEHR-EHR-SECTION.soap.v0 (0.0.1-alpha) | SOAP 見出し | Issue #99（対象 #42、2026-11-29 追加）。DRAFT。at0001 主観的情報（S）、at0002 客観的情報（O）、at0003 評価（A）、at0004 計画（P）。要確認 5 行は未校正 |
| openEHR-EHR-CLUSTER.dosage.v2 (2.0.3) | 用法 | Issue #69。therapeutic_direction.v1 の「用法」SLOT に入る。at0164 用法の順序、at0144 用量、at0176 換算用量、at0178 用量の説明、at0135 用量計算式、at0134 投与速度、at0102 投与時間、at0037 日内の服用タイミング。要確認 6 行は未校正 |
| openEHR-EHR-CLUSTER.timing_daily.v1 (1.0.2) | 服用タイミング（日内） | Issue #70。dosage.v2 の「日内の服用タイミング」SLOT に入る。at0003 頻度、at0014 間隔、at0004 特定の時刻、at0039 特定のイベント、at0026 イベント名、at0040 時間のずれ、at0023 厳密なタイミングが必須、at0024 頓用、at0025 頓用の基準、at0027 服用タイミングの説明、at0035 実施・休止サイクル。要確認 7 行は未校正 |
| openEHR-EHR-OBSERVATION.laboratory_test_result.v1 (1.2.8) | 臨床検査結果 | Issue #78。at0005 検査名、at0065 検体の詳細情報、at0097 検査結果、at0073 検査全体の状態、at0075 検査全体の状態の日時、at0077 診断サービス区分、at0057 結論、at0098 検査診断、at0122 構造化された検査診断、at0100 提供された臨床情報、at0118 マルチメディア表現、at0113 交絡因子、at0017 受領検査室、at0094 検査依頼の詳細情報、at0110 検査実施の詳細情報、at0111 臨床現場即時検査（POCT）、at0121 検査方法。要確認 25 行は未校正 |
| openEHR-EHR-CLUSTER.laboratory_test_analyte.v1 (1.2.3) | 検査項目結果 | Issue #79。laboratory_test_result.v1 の「検査結果」SLOT に入る。at0024 検査項目名、at0001 検査項目の結果、at0004 基準範囲に関する補足、at0005 結果状態、at0006 結果状態の日時、at0025 検証日時、at0026 検体、at0027 検査項目結果の順序、at0028 検査方法、at0031 分析実施日時、at0032 認定の有無、at0014 検査項目結果の詳細情報、at0003 コメント。要確認 12 行は未校正 |
| openEHR-EHR-CLUSTER.specimen.v1 (1.1.3) | 検体 | Issue #80。laboratory_test_result.v1 の「検体の詳細情報」SLOT に入る。at0029 検体の種類、at0001 検査室検体識別子、at0088 外部識別子、at0003 親検体識別子、at0034 受領日時、at0080 容器数、at0007 採取方法、at0079 採取の説明、at0008 採取条件、at0067 採取環境、at0015 採取日時、at0087 採取部位、at0013 構造化された採取部位、at0070 検体採取者識別子、at0071 検体採取者の詳細情報、at0005 危険性の警告、at0027 物理的特性、at0041 検査への適否、at0042 検体の品質の問題、at0097 検体の説明、at0098 検体ラベル、at0099 組織片の数。要確認 26 行は未校正 |
| openEHR-EHR-COMPOSITION.encounter.v1 (1.0.12) | 診察 | Issue #83。校正済み（2026-12-18。interaction＝対話、medication summary＝処方要約、face-to-face interaction＝直接の対話）。encounter＝診察（用語集どおり）。at0002 Extension |
| openEHR-EHR-COMPOSITION.report.v1 (1.3.1) | 報告書 | Issue #82。校正済み（2026-12-23。carry＝格納する、aspects＝観点、activities＝診療行為）。report (document)＝報告書（用語集どおり）。report-result.v1 の特殊化元。at0002 報告書 ID、at0005 状態、at0007 コメント |
| openEHR-EHR-COMPOSITION.report-result.v1 (1.1.0) | 結果報告書 | Issue #81。校正済み（2026-12-23。time-related＝特定の時点に関連した）。report.v1 の特殊化（at0000.1）。親から継承したノード（at0000 報告書、at0002 報告書 ID、at0005 状態、at0007 コメント）は report.v1 と同じ訳 |
| openEHR-EHR-OBSERVATION.height.v2 (2.1.1) | 身長（立位/臥位） | Issue #85。要確認（他候補: 身長/体長、身長）。at0004 身長（立位/臥位）、at0014 体位（at0016 立位、at0020 臥位）、at0019 交絡因子、at0018 コメント、at0011 機器、at0021 出生時。要確認 10 行は未校正 |
| openEHR-EHR-OBSERVATION.body_mass_index.v2 (2.1.0) | 体格指数（BMI） | Issue #86。要確認（他候補: BMI）。at0004 BMI、at0013 臨床的解釈、at0012 コメント、at0011 交絡因子、at0006 入力方法（at0007 自動入力、at0008 直接入力）、at0010 計算式。要確認 7 行は未校正 |
| openEHR-EHR-OBSERVATION.respiration.v2 (2.0.12) | 呼吸 | Issue #117。at0004 呼吸数、at0005 規則性、at0016 深さ、at0062 有無、at0009 臨床的解釈、at0024 臨床的記述、at0070 コメント、at0065 体位、at0037 労作、at0055 吸入酸素、at0056 交絡因子。要確認 15 行は未校正 |
| openEHR-EHR-OBSERVATION.pulse_oximetry.v1 (1.1.6) | パルスオキシメトリ | Issue #118。at0006 SpO₂、at0044 SpOC、at0045 SpCO、at0046 SpMet、at0054 波形、at0060 マルチメディア画像、at0058 解釈、at0036 コメント、at0015 吸入酸素、at0034 労作、at0016 交絡因子、at0009 センサー装着部位、at0061 動脈管前後、at0018 オキシメータ。校正 2026-12-26 |
| openEHR-EHR-OBSERVATION.pulse.v2 (2.0.9) | 脈拍/心拍 | Issue #116。at0004 脈拍数/心拍数、at0005 規則性、at1055 不整の種類、at1005 有無、at1030 性状、at1022 臨床的記述、at1023 臨床的解釈、at1058 リズム、at1059 コメント、at1036 最大、at0013 体位、at1017 労作、at1018 交絡因子、at1019 方法、at1037 測定部位、at1013 機器。要確認 18 行は未校正 |
| openEHR-EHR-SECTION.problem_list.v0 (0.0.1-alpha) | プロブレムリスト | Issue #107。校正 2026-12-25。COMPOSITION.problem_list.v2 と同じ概念名。at0001 プロブレム、診断、懸念点、健康上の問題の経過、at0002 処置、at0003 除外の記述、at0004 欠落情報 |
