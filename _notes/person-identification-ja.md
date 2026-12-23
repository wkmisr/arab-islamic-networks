---
layout: note
title: "人名録の人物同定に生成AIを使う"
subtitle: "AINet-DBにおける同定精度の検討と費用の試算"
lang: ja
date: 2026-12-23
author: "熊倉和歌子"
affiliation: "慶應義塾大学"
orcid: "https://orcid.org/0000-0002-2188-7769"
topic: "人物同定（日本語）"
summary: "人名録『輝く光』の人物同定を複数の生成AIで試みた。二度の試行をもとに、同定精度と、約12万件の言及を同定・検証するためのAPI利用料を検討する。"
description: "AINet-DBにおける同定精度の検討と費用の試算"
permalink: /notes/person-identification-ja/
doi: "10.5281/zenodo.25554920"
zenodo_url: "https://zenodo.org/records/25554920"
zenodo_version: "1.0"
license: "CC BY 4.0"
grant_number: "JP26K00196"
---

<div lang="ja" style="overflow-wrap:anywhere;contain:inline-size">
<p style="font-size:1.18em;line-height:1.5">AINet-DBにおける同定精度の検討と費用の試算</p>
<p><a lang="en" hreflang="en" href="{{ '/notes/person-identification-en/' | relative_url }}">Read in English</a> · <a href="https://zenodo.org/records/25554920/files/Kumakura_2026_AINet-DB_person-identification_ja_20261223.pdf?download=1">日本語版PDF</a></p>
<p style="font-size:.9em;color:var(--muted)"><a href="https://zenodo.org/records/25554920">Zenodo · v1.0</a> &nbsp; DOI <a href="https://doi.org/10.5281/zenodo.25554920">10.5281/zenodo.25554920</a></p>
<p>「わが友イブン・ファフドが彼から聴いた」（<bdi dir="rtl" lang="ar" style="font-family:var(--arabic);font-size:1.22em">سمع منه صاحبنا ابن فهد</bdi>）。これは、サハーウィー（1497年没）の人名録『輝く光』第1巻256頁にある一節である。</p>
<p>「彼」は、この伝記で取り上げられた人物（被伝者）を指す。では、「聴いた」のはイブン・ファフド家のどの人物か。というのも、マッカのイブン・ファフド家は何代にもわたって学者をしてきたウラマー名家であり、家名だけでは一人に絞れないのである。この事例では、著者であるサハーウィーが、わざわざ「わが友」と書き添えていることが手がかりになる。</p>
<p>科研費による共同研究「統合型人名録DBに基づくアラブ・イスラーム社会のネットワークの比較研究」では、アラビア語の人名録から人々の関係をたどるため、データベース（AINet-DB）を構築している。先の一節から誰が誰に学んだかを記録するには、まず、『輝く光』の中に、このイブン・ファフドに独立した伝記（本伝）があるかどうかを調べる必要がある。これが本稿でいう人物同定である。</p>
<p>同書には約1万4千の項目がある。同じ人物でも、本文に三度登場すれば、同定の対象は3件となる。校閲を終えた約3,900項目から推計すると、こうした人物への言及は全体で約12万件にのぼる。</p>
<p>これまでは、次の手順で同定を進めてきた。まず、作業者が専用のアプリケーションを通じて、GoogleのGemini（モデル名の記録が残る項目ではGemini 3.5 Flash）に初版を作成させる。次に、AnthropicのClaude（時期によりClaude Opus 4.8、Claude Fable 5、Claude Fable 5.1、Claude Opus 5）が、初版を原文と照合して点検する。そのうえで、確証の得られなかった同定に限って、研究代表者が裁定を下す。本稿では、この手順を経た伝記を「校閲済みの伝記」、その登録内容を「校閲済みデータ」と呼ぶ。なお、このうち初期の175項目は、Claudeではなく研究代表者自身が点検した。このような形でデータを作成していく際のコスト——つまり、同定の作業と、その結果の校閲に生成AIを用いた場合、費用はどの程度になるだろうか。そこで、2026年12月に、同定とその検証を複数の生成AIに行わせる試行を二度行った。本稿に示す金額は、2026年12月18日に各社の公式の料金表で照合した単価と、1ドル＝160円の換算による。</p>
<h2>校閲済みの伝記98件を用いた比較</h2>
<p>最初の試行では、校閲済みの伝記を長さに応じて三つのグループに分け、各グループから無作為に計98件を選んだ。そこに含まれる人物への言及は365件である。各モデルに伝記の全文と同定対象とする人物への言及を示し、人名や系譜の検索と、『輝く光』内の他の伝記の参照などを行わせた。その際、校閲済みの同定結果は参照できないようにした。</p>
<p>独立した本伝のある人物については、試行の過程でモデルが選んだ本伝の番号と、校閲を経て試行時に登録されていた番号とを照合した。試行の時点で本伝がないと登録されていた場合には、モデルも試行の過程で本伝がないと判断すれば一致とした。表1の一致率では、判定を保留した言及も分母に含めている。</p>
<p id="table-ja-1" style="margin:1.35rem 0 .5rem"><strong>表1　校閲済みデータとの一致率とAPI利用料（98伝記、365件の言及）</strong></p>
<div tabindex="0" role="region" aria-labelledby="table-ja-1" style="max-width:100%;overflow-x:auto">
<table aria-labelledby="table-ja-1" style="min-width:31rem;overflow-wrap:normal;line-height:1.5">
<thead>
<tr><th scope="col">モデル</th><th scope="col">一致率</th><th scope="col">保留（件）</th><th scope="col">1件あたり（米ドル）</th></tr>
</thead>
<tbody>
<tr><th scope="row">GPT-6 Luna</th><td>74.8%</td><td>65</td><td>0.0024</td></tr>
<tr><th scope="row">Claude Haiku 5.5</th><td>77.3%</td><td>47</td><td>0.0026</td></tr>
<tr><th scope="row">Gemini 3.5 Flash-Lite</th><td>58.9%</td><td>16</td><td>―</td></tr>
<tr><th scope="row">Gemini 3.8 Flash</th><td>91.8%</td><td>3</td><td>0.020</td></tr>
<tr><th scope="row">Claude Sonnet 5.5</th><td>88.2%</td><td>21</td><td>0.033</td></tr>
<tr><th scope="row">GPT-6.2 Sol</th><td>83.6%</td><td>31</td><td>0.035</td></tr>
</tbody>
</table>
</div>
<p style="font-size:.91em;line-height:1.65;color:var(--muted)">利用料は試行時の概算。Claude Haiku 5.5の長文入力に対する割増は含まない。Gemini 3.8 Flashの利用料は、2026年12月31日までの単価による。Googleの料金表には、100万トークンあたりの単価として、2026年12月31日までは入力0.75ドル・出力3.75ドル、2027年1月1日からは入力1.50ドル・出力7.50ドルと掲載されている。Gemini 3.5 Flash-Liteは試算に使った単価と公表単価が異なるため、金額を示していない。</p>
<p style="font-size:.91em;line-height:1.65;color:var(--muted)">料金表　<a href="https://ai.google.dev/pricing">Gemini Developer API pricing</a>（2026年12月18日参照）、<a href="https://platform.claude.com/docs/en/about-claude/pricing">Claude Platform pricing</a>（2026年12月20日参照）、<a href="https://developers.openai.com/api/docs/pricing">OpenAI API pricing</a>（2026年12月20日参照）</p>
<h2>二つの伝記にみえる軍事職の継承</h2>
<p>試行過程におけるモデルの判定と校閲済みデータが食い違ったとき、どちらに誤りがあるかは、原文にあたる必要がある。たとえば、第3巻7頁に始まる伝記には、ある軍人の後を継いで十騎長となった人物の名が「シャーズィバク・ミン・サディーク（<bdi dir="rtl" lang="ar" style="font-family:var(--arabic);font-size:1.22em">شاذبك من صديق</bdi>）」と記されている。2026年8月の点検では、Claude Fable 5がこの人物の本伝を見つけられず、仮の番号を付していた。</p>
<p>ところが、表1のうちGemini 3.5 Flash-Liteを除く五つのモデルは、いずれも同じ巻の290頁にある伝記を挙げた。そこには、十騎長となった経緯について「バルドバク・アルムハンマディー・アッタウィールに代わって（<bdi dir="rtl" lang="ar" style="font-family:var(--arabic);font-size:1.22em">عوضا عن بردبك المحمدي الطويل</bdi>）」とあり、前任者の名が明記されている。その名は7頁の伝記の被伝者の名と一致する。一方の伝記に後任者の名が、もう一方には前任者の名がある。そこで、Claude Fable 5.2が二つの伝記の原文を照合し、別のセッションのClaudeによる独立の点検と研究代表者の裁定を経て、7頁の伝記に登場する後任者を290頁の伝記の被伝者と同定し、登録を改めた。</p>
<p>この例を含め、五つのモデルのうち三つ以上が登録内容と異なる同一の本伝を挙げた例は13件あった。この13件について、Claude Fable 5.2に原文を再読させて分類した。そのうち5件は、校閲済みデータの側の誤りと判断されたため、研究代表者の裁定を経て登録を訂正した。ほかの5件は、試行より前の校閲の段階で同定が保留されていた通称に対して、モデルが候補を挙げたものであった。これらは、1件が研究代表者の裁定で保留とされ、4件がClaudeの点検（うち3件はClaude Fable 5.1）において保留とされていたものであった。残る3件は、まだ研究代表者の裁定を経ておらず、以下はClaude Fable 5.2の判断である。2件は、原文を再読しても、登録内容とモデルが挙げた本伝のどちらが正しいか決められなかった。最後の1件は、原文に照らして、同じ本伝を挙げたモデルの側が誤っていると判断した。この本伝は被伝者の祖父のもので、五つのうち三つのモデルが挙げていた。校閲済みデータは、この人物に仮の番号を付している。</p>
<h2>判定が分かれた言及の再検討</h2>
<p>最初の試行では、比較的安価なClaude Haiku 5.5（以下、Haiku）とGPT-6 Luna（以下、Luna）が同じ本伝を選んだのは365件中204件、いずれも本伝を見いだせなかったのは59件であった。残る102件について、別のモデルに改めて同定作業を行わせた。</p>
<p>ここで費用の計算に関わるのが、「1件」をどう数えるかである。本稿では、同定の対象となる言及1つを1件と数える。一方、モデルへの依頼は、伝記1つを単位として行う。再検討を要する言及は365件のうち102件（28%）にすぎないが、それらは98伝記のうち63伝記に散らばっていた。この63伝記に登場する人物をすべて同定し直すと、費用は当初の見込みほど下がらなかった。そこで、再検討を行うモデルには、文脈を参照できるように伝記の全文を示したうえで、HaikuとLunaの判定が分かれた言及だけを指定して同定を求めた。同じ伝記に含まれるほかの言及については、HaikuとLunaの判定をそのまま用い、改めて同定させていない。これにより、再検討の対象は、63伝記に含まれる言及252件のすべてではなく、判定が分かれた102件だけとなった。</p>
<p>最初からClaude Sonnet 5.5（以下、Sonnet）に全件の同定を求めた場合、言及1件あたりの利用料は0.033ドルであった。HaikuとLunaの判定を照合し、残る102件だけをSonnetに再検討させると、最初の二つのモデルの利用料を含めて1件あたり平均0.018ドルとなった。</p>
<p>この102件について、Sonnetは24件で、Gemini 3.8 Flash（以下、Flash）は2件で判定を保留した。保留の件数も分母に含めると、判断を留保した場合も、別人の本伝を選んだ場合も、一致率には同じように影響する。そこで次の試行では、何件一致したかに加え、どのような誤りが生じたかを検討した。</p>
<h2>上位のモデルとの比較</h2>
<p>HaikuとLunaの判定が分かれた言及を含む63伝記（同定の対象となる人物への言及252件）について、各社の上位のモデルにすべての言及の同定を求め、同じ63伝記での中位のモデルの結果と比べた。</p>
<p id="table-ja-2" style="margin:1.35rem 0 .5rem"><strong>表2　上位のモデルと中位のモデルの比較（63伝記、252件の言及）</strong></p>
<div tabindex="0" role="region" aria-labelledby="table-ja-2" style="max-width:100%;overflow-x:auto">
<table aria-labelledby="table-ja-2" style="min-width:26rem;overflow-wrap:normal;line-height:1.5">
<thead>
<tr><th scope="col">モデル</th><th scope="col">一致率</th><th scope="col">1件あたり（米ドル）</th></tr>
</thead>
<tbody>
<tr><th scope="row">Claude Sonnet 5.5</th><td>84.9%</td><td>0.035</td></tr>
<tr><th scope="row">Claude Opus 5.5</th><td>86.1%</td><td>0.052</td></tr>
<tr><th scope="row">GPT-6.2 Sol</th><td>79.4%</td><td>0.035</td></tr>
<tr><th scope="row">GPT-6.2 Astra</th><td>84.5%</td><td>0.097</td></tr>
<tr><th scope="row">Gemini 3.8 Flash</th><td>89.7%</td><td>0.021</td></tr>
</tbody>
</table>
</div>
<p>Claude Opus 5.5の一致率はSonnetを1.2ポイント上回り、利用料は約1.5倍であった。GPT-6.2 AstraはGPT-6.2 Solを5.1ポイント上回ったが、利用料は約2.7倍で、一致率は他社の中位のモデルと同程度にとどまった。Googleの上位のモデル（Gemini 4 Argon）は、新規の利用者への提供が終了しており、63伝記すべてで実行できなかった。</p>
<p>さらに、HaikuとLunaの判定が分かれた102件だけを、Claude Fable 5.2に同定させた。一致率は76.5%で、同じ102件でのFlash（75.5%）との差は1ポイント、利用料は約7倍であった。</p>
<p>この規模の試行では、上位のモデルを用いる利点は確認できなかった。なお、Claude Fable 5.2は本試行の指針と指示文の作成に、GPT-6.2 Astraは本稿の校閲に用いたモデルである。</p>
<h2>研究代表者による同定結果の確認</h2>
<p>二度目の試行には、指針の作成にも最初の試行にも使わずにおいた伝記8件を用いた。研究代表者と、マムルーク朝史を専門とする研究分担者2名のうち、各伝記を少なくとも2名が担当した。まず各自が独立に人物への言及を拾った。少なくとも1名が人物として拾った言及は74件あり、これを同定の対象とした。</p>
<p>次に、モデル名を伏せ、回答の順序を言及ごとに入れ替えて、研究代表者が同定案を確認した。複数の同定案が提示された場合には、候補となった人物の伝記などを参照して判断した。最終的に判断を留保した5件を除く69件について、研究代表者の判定と各方式の結果を比較した。</p>
<p id="table-ja-3" style="margin:1.35rem 0 .5rem"><strong>表3　研究代表者の判定との照合（8伝記、判定が確定した69件）</strong></p>
<div tabindex="0" role="region" aria-labelledby="table-ja-3" style="max-width:100%;overflow-x:auto">
<table aria-labelledby="table-ja-3" style="min-width:35rem;overflow-wrap:normal;line-height:1.5">
<thead>
<tr><th scope="col">同定の方法</th><th scope="col">一致</th><th scope="col">誤同定</th><th scope="col">見落とし</th><th scope="col">その他</th><th scope="col">一致率</th></tr>
</thead>
<tbody>
<tr><th scope="row">Haiku単独</th><td>63</td><td>1</td><td>2</td><td>3</td><td>91.3%</td></tr>
<tr><th scope="row">Luna単独</th><td>65</td><td>0</td><td>1</td><td>3</td><td>94.2%</td></tr>
<tr><th scope="row">Haiku・LunaとSonnet</th><td>66</td><td>0</td><td>1</td><td>2</td><td>95.7%</td></tr>
<tr><th scope="row">Haiku・LunaとFlash</th><td>67</td><td>1</td><td>1</td><td>0</td><td>97.1%</td></tr>
</tbody>
</table>
</div>
<p style="font-size:.91em;line-height:1.65;color:var(--muted)">一致率以外の数値は件数。下2行では、HaikuとLunaの判定が一致しない場合にのみ、SonnetまたはFlashが再検討した。誤同定は誤った本伝に結びつけた場合、見落としは該当する本伝を見いだせなかった場合を指す。その他には保留や判定区分の取り違えを含む。</p>
<p>研究代表者は、評価の対象であるモデルの回答を見たうえで判断している。複数のモデルが同じ誤りを犯し、確認の際にも見過ごせば、表3では「一致」に数えられる。実際、研究代表者は74件中12件について、モデルの回答を見る前に自分で同定を試みていた。そのうち3件では、モデルの回答を見た後、モデルが挙げた別の伝記を読んで、研究代表者自身が回答を見る前に下していた当初の判断を改めた。このように、研究代表者の判定がモデルの回答に動かされた事例を考慮すると、表3の一致率を、そのまま未知の伝記に対する正答率とみなすことはできない。</p>
<p>この結果を受けて、今後の同定作業では、再検討にSonnetを採用することにした。Flashの方が一致した件数は1件多かったが、Sonnetでは今回、誤同定がなかったためである。たとえば冒頭のイブン・ファフドを一世代取り違えると、史料に記されていない師弟関係がデータベースに残ってしまうので、この点を重大と判断した。</p>
<h2>本伝が見つからなかった場合の再検索</h2>
<p>表3の下2行にある「見落とし」は、同じ1件である。HaikuとLunaのいずれも本伝を見つけられず、回答が一致したため、再検討の対象から外れた。この結果の検証のために別のモデル（GPT-6.2 Sol）に改めて検索させたところ、該当する本伝が見つかった。</p>
<p>この事例から、二つのモデルがともに本伝を見いだせなかった場合は、必ず再検索することにした。一方、両モデルが同じ本伝を選んだ場合にも、検証は必要だろうか。ここでいう検証とは、両モデルの答えを伏せたうえで、別のモデルに候補となる本伝を複数示し、そのなかから該当するものを選ばせて、同じ本伝が選ばれるかを確かめる手続きである。二度目の試行では、両モデルの同定結果が一致した37件について、この検証を行ったところ、訂正はなかった。ただし、最初の試行では同じ本伝を選んだ204件のうち9件で、校閲済みデータとの食い違いがあった。両モデルの選択が一致した場合にも一律に検証するかどうかについては、もう少し検証が必要だと考えている。</p>
<h2>約12万件の同定と検証にかかる費用</h2>
<p>二度目の試行で、HaikuとLunaにSonnetを組み合わせた場合の利用料をもとに、全体の費用を試算した。試算にあたっては、検証の範囲が異なる二つの案を立てた。二つのモデルがともに本伝を見いだせなかった場合の再検索は、どちらの案でも行う。二つの案の違いは、二つのモデルが同じ本伝を選んだ場合にも、別のモデルに候補を比較させるかどうかである。</p>
<p id="table-ja-4" style="margin:1.35rem 0 .5rem"><strong>表4　検証の範囲によるAPI利用料の違い（約12万件、1ドル＝160円）</strong></p>
<div tabindex="0" role="region" aria-labelledby="table-ja-4" style="max-width:100%;overflow-x:auto">
<table aria-labelledby="table-ja-4" style="min-width:28rem;overflow-wrap:normal;line-height:1.5">
<thead>
<tr><th scope="col">検証の範囲</th><th scope="col">全体の概算（米ドル）</th><th scope="col">円換算</th></tr>
</thead>
<tbody>
<tr><th scope="row">再検索と、Sonnetが同定した分の候補比較</th><td>約2,700</td><td>約43万円</td></tr>
<tr><th scope="row">再検索と、すべての同定結果の候補比較</th><td>約4,300</td><td>約69万円</td></tr>
<tr><th scope="row">参考 同定のみ（検証なし）</th><td>約1,400</td><td>約22万円</td></tr>
</tbody>
</table>
</div>
<p style="font-size:.91em;line-height:1.65;color:var(--muted)">各方式の概算額を円に換算した。単価は2026年12月18日に各社の公式の料金表で照合した。人名などを本文から抽出する費用、地名・出来事などの処理費用、人件費は含まない。</p>
<p>校閲済みの伝記には、本文1,000字あたり約17件の言及があった。この割合を全体の約714万字にあてはめると約12万件となる。ただし、この件数は概算である。校閲済みの伝記は短い項目に偏っており、長い伝記では言及の密度が異なる可能性がある。費用の計算に使ったのは8伝記の実績に限られる。何十人もの師の名を列挙する長い伝記では、1件あたりの費用も変わりうる。</p>
<p>研究代表者による確認にかかる時間は、まだ見積もりがない。研究代表者が14件を個別に検討するのに計約20分を要したが、残る60件の確認に要した時間は計っていない。今後は、判定が一致した場合も含めて、原文の確認に要した時間と、その結果、同定を改めた件数を記録したい。</p>
<h2>二つの試行のまとめ</h2>
<p>本稿で述べた二つの試行の違いを、表5にまとめる。</p>
<p id="table-ja-5" style="margin:1.35rem 0 .5rem"><strong>表5　二つの試行の対比</strong></p>
<div tabindex="0" role="region" aria-labelledby="table-ja-5" style="max-width:100%;overflow-x:auto">
<table aria-labelledby="table-ja-5" style="min-width:39rem;overflow-wrap:normal;line-height:1.5">
<thead>
<tr><th scope="col">項目</th><th scope="col">最初の試行</th><th scope="col">二度目の試行</th></tr>
</thead>
<tbody>
<tr><th scope="row">時期</th><td>2026年12月4〜8日</td><td>2026年12月14〜17日</td></tr>
<tr><th scope="row">目的</th><td>モデルとその組み合わせ方によって、一致率と利用料がどう変わるかを比べる</td><td>選んだ組み合わせを、指針の作成に使っていない伝記で確かめ、検証を含めた費用を試算する</td></tr>
<tr><th scope="row">対象</th><td>校閲済みの伝記98件、言及365件</td><td>指針の作成にも最初の試行にも使っていない伝記8件、言及74件</td></tr>
<tr><th scope="row">言及の拾い方</th><td>校閲済みデータに登録されている言及を用いた</td><td>研究代表者と研究分担者2名のうち、各伝記につき少なくとも2名が独立に拾い、少なくとも1名が拾った言及を対象とした</td></tr>
<tr><th scope="row">照合の基準</th><td>試行時の校閲済みデータの登録内容</td><td>研究代表者がモデルの回答を確認して下した判定</td></tr>
<tr><th scope="row">比べたもの</th><td>3社のモデルの単独での結果と、HaikuとLunaの判定が分かれた言及を別のモデルに再検討させる方式（表1・表2）</td><td>HaikuとLunaに、SonnetまたはFlashを組み合わせる二つの方式（表3）</td></tr>
<tr><th scope="row">別のモデルによる検証</th><td>行っていない</td><td>候補の比較と再検索を行った</td></tr>
<tr><th scope="row">得られた結果</th><td>HaikuとLunaの判定が一致した言及はそのまま採り、分かれた言及だけを再検討させる方式を得た。上位のモデルを用いる利点は確認できなかった。校閲済みデータの登録5件を訂正した</td><td>再検討にSonnetを採用することにした。二つのモデルがともに本伝を見いだせなかった場合は必ず再検索することにした。全件の費用を試算した（表4）</td></tr>
<tr><th scope="row">留意点</th><td>基準とした登録内容そのものに誤りが含まれていた</td><td>基準はモデルの回答を見たうえでの判定であり、対象も8伝記に限られる</td></tr>
</tbody>
</table>
</div>
<h2>試行条件と限界</h2>
<p>2026年12月4〜8日の比較では、各社のモデルに共通の指針と指示文を与え、人名検索、系譜の照合、前後の項目の参照、本文の閲覧、全文検索、典拠表の参照を可能にした。12月14〜17日の試行に先立って指針と指示文を改訂したため、二つの試行の一致率は直接比較できない。二度目の試行のAPI利用料は、両方式の検証を含めて計4.80ドルであった。</p>
<p>表1と表2は、試行時の登録内容との照合である。その後、イブン・ファフド家の人物の同定に関する取り決めを見直し、最初の試行に含まれる言及のうち3件の登録を改めた。改めた後の登録内容と照合しても、各モデルの順位は変わらない。</p>
<p>指針、指示文および検索機能は、いずれもClaudeを用いて作成した。Anthropic社のモデルが解釈しやすい書き方になっており、比較が同社のモデルに有利に働いた可能性は排除できない。最初の試行で一致率が最も高かったのはGoogle社のGemini 3.8 Flashであったが、採用した方式はAnthropic社のHaikuとSonnetを含む。Anthropic社のモデルのほうが指針と指示文をよく理解でき、それがこの選択に影響した可能性があるため、この点を本試行の限界として記しておく。</p>
<h2>謝辞</h2>
<p>二度目の試行で用いた伝記8件から人物への言及を拾う作業は、研究代表者のほか、研究分担者の伊藤隆郎氏（神戸大学）と太田（塚田）絵里奈氏（東京大学）が行った。記して感謝する。</p>
<h2>生成AIの利用</h2>
<p>Claude Fable 5.2とClaude Opus 5.5を、指針・指示文の作成、検索機能と実行・集計用プログラムの作成、集計および本稿の起草に、GPT-6.2 Astraを本稿の校閲に用いた。同定結果の採否と登録内容の訂正は研究者が判断した。</p>
<div style="border-top:1px solid var(--line);margin-top:2rem;padding-top:1rem;font-size:.9em;color:var(--muted)">
<p>本研究は JSPS 科研費 JP26K00196 の助成を受けた。<br>© 2026 熊倉和歌子。本稿は Creative Commons 表示 4.0 国際（<a rel="license" href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>）ライセンスで提供する。</p>
</div>
</div>
