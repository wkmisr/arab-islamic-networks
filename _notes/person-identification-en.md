---
layout: note
title: "Using generative AI to identify persons in a biographical dictionary"
subtitle: "Identification accuracy and estimated costs in AINet-DB"
lang: en
date: 2026-12-23
author: "Wakako Kumakura"
affiliation: "Keio University"
orcid: "https://orcid.org/0000-0002-2188-7769"
topic: "Person identification (English)"
summary: "Two trials with generative AI models tested how accurately they could identify people in al-Sakhāwī’s biographical dictionary and what it would cost to identify and verify about 120,000 mentions."
description: "Identification accuracy and estimated costs in AINet-DB"
permalink: /notes/person-identification-en/
doi: "10.5281/zenodo.25554920"
zenodo_url: "https://zenodo.org/records/25554920"
zenodo_version: "1.0"
license: "CC BY 4.0"
grant_number: "JP26K00196"
---

<div lang="en" style="overflow-wrap:anywhere;contain:inline-size">
<p style="font-size:1.18em;line-height:1.5">Identification accuracy and estimated costs in AINet-DB</p>
<p><a lang="ja" hreflang="ja" href="{{ '/notes/person-identification-ja/' | relative_url }}">日本語で読む</a> · <a href="https://zenodo.org/records/25554920/files/Kumakura_2026_AINet-DB_person-identification_en_20261223.pdf?download=1">English PDF</a></p>
<p style="font-size:.9em;color:var(--muted)"><a href="https://zenodo.org/records/25554920">Zenodo · v1.0</a> &nbsp; DOI <a href="https://doi.org/10.5281/zenodo.25554920">10.5281/zenodo.25554920</a></p>
<p>“Our friend Ibn Fahd heard from him” (<bdi dir="rtl" lang="ar" style="font-family:var(--arabic);font-size:1.22em">سمع منه صاحبنا ابن فهد</bdi>). This is a passage on page 256 of volume 1 of <em>al-Ḍawʾ al-lāmiʿ</em> (“The Shining Light”), the biographical dictionary of al-Sakhāwī (d. 1497).</p>
<p>“Him” refers to the person treated in this biography (the biographee). Which member of the Ibn Fahd family, then, “heard” from him? Here, “hearing” from a teacher means studying with the teacher by listening to the oral transmission of texts. The Ibn Fahd family of Mecca was a distinguished family of ulama that produced scholars over many generations. The family name alone cannot tell us which member is meant. In this case, the clue is that the author, al-Sakhāwī, took the trouble to add “our friend.”</p>
<p>In the joint research project “Comparative Studies on Arab-Islamic Social Networks Based on Integrated Biographical Databases,” funded by KAKENHI (Grants-in-Aid for Scientific Research), we are building a database (AINet-DB) in order to use Arabic biographical dictionaries to trace relationships among people. To record from the passage above who studied with whom, we first need to find out whether this Ibn Fahd has a biography dedicated to him (hereafter, a dedicated biography) within <em>al-Ḍawʾ al-lāmiʿ</em>. This is what this article calls person identification.</p>
<p>The work contains about 14,000 entries. If the same person appears three times in the text, each mention counts separately. Based on the roughly 3,900 entries reviewed so far, we estimate that the work as a whole contains about 120,000 mentions of people.</p>
<p>Until now, identification has proceeded by the following steps. First, a research assistant has Google’s Gemini (Gemini 3.5 Flash in the entries where the model name is recorded) produce a first draft of the data through a dedicated application. Next, Anthropic’s Claude (Claude Opus 4.8, Claude Fable 5, Claude Fable 5.1 or Claude Opus 5, depending on the period) checks the first draft against the original text. Then the principal investigator (PI) gives a ruling, but only on those identifications that could not be confirmed. We call a biography that has gone through this process a “reviewed biography” and the data recorded for it “reviewed data.” For 175 early entries, the PI performed the check in place of Claude. How much does it cost to compile the data this way, using generative AI both to identify people and to review the results? To find out, we ran two trials in December 2026 in which several generative AI models identified people and verified the results. The amounts shown in this article are based on unit prices checked against each company’s official price list on 18 December 2026, and on a conversion rate of 1 US dollar = 160 yen.</p>
<h2>Comparison using 98 reviewed biographies</h2>
<p>In the first trial, we divided the reviewed biographies into three groups according to length and randomly selected biographies from each group, for a total of 98. They contain 365 mentions of persons. For each biography, we gave the models the full text and indicated which mentions to examine. The models searched for personal names and genealogies and consulted other biographies in <em>al-Ḍawʾ al-lāmiʿ</em>, among other tasks. They had no access to the reviewed identification results.</p>
<p>For people with a dedicated biography, we compared the ID number of the biography selected by the model during the trial with the ID number recorded in the reviewed data at the time of the trial. Where the reviewed data at that time indicated that there was no dedicated biography, we counted a match if the model reached the same conclusion during the trial. In the agreement rates in Table 1, mentions on which judgment was withheld are also included in the denominator.</p>
<p id="table-en-1" style="margin:1.35rem 0 .5rem"><strong>Table 1. Agreement with the reviewed data and API usage fees (98 biographies, 365 mentions)</strong></p>
<div tabindex="0" role="region" aria-labelledby="table-en-1" style="max-width:100%;overflow-x:auto">
<table aria-labelledby="table-en-1" style="min-width:31rem;overflow-wrap:normal;line-height:1.5">
<thead>
<tr><th scope="col">Model</th><th scope="col">Agreement rate</th><th scope="col">Judgment withheld (no. of mentions)</th><th scope="col">Per mention (USD)</th></tr>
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
<p style="font-size:.91em;line-height:1.65;color:var(--muted)">The fees are rough estimates made at the time of the trial. The surcharge for long inputs to Claude Haiku 5.5 is not included. The fee for Gemini 3.8 Flash is based on the unit price valid until 31 December 2026. Google’s price list gives, as the unit price per million tokens, 0.75 dollars for input and 3.75 dollars for output until 31 December 2026, and 1.50 dollars for input and 7.50 dollars for output from 1 January 2027. For Gemini 3.5 Flash-Lite no amount is shown, because the unit price used in the estimate differs from the published unit price.</p>
<p style="font-size:.91em;line-height:1.65;color:var(--muted)">Price lists: <a href="https://ai.google.dev/pricing">Gemini Developer API pricing</a> (accessed 18 December 2026), <a href="https://platform.claude.com/docs/en/about-claude/pricing">Claude Platform pricing</a> (accessed 20 December 2026), <a href="https://developers.openai.com/api/docs/pricing">OpenAI API pricing</a> (accessed 20 December 2026)</p>
<h2>Succession to a military office as seen in two biographies</h2>
<p>When a model’s judgment in the course of the trial and the reviewed data disagree, one has to go to the original text to tell which side is in error. For example, the biography beginning on page 7 of volume 3 names “Shādhibak min Ṣadīq” (<bdi dir="rtl" lang="ar" style="font-family:var(--arabic);font-size:1.22em">شاذبك من صديق</bdi>) as the person who succeeded a military officer as amir of ten. During the August 2026 check, Claude Fable 5 could not find a dedicated biography for Shādhibak and assigned him a provisional ID number.</p>
<p>However, the five models in Table 1 other than Gemini 3.5 Flash-Lite all pointed to the biography on page 290 of the same volume. In describing how Shādhibak became amir of ten, the biography explicitly names his predecessor in the phrase “in place of Bardbak al-Muḥammadī al-Ṭawīl” (<bdi dir="rtl" lang="ar" style="font-family:var(--arabic);font-size:1.22em">عوضا عن بردبك المحمدي الطويل</bdi>). This name matches that of the biographee on page 7. One biography has the successor’s name, and the other has the predecessor’s name. Claude Fable 5.2 then compared the original texts of the two biographies. After an independent check by Claude in a separate session and a ruling by the PI, we identified the successor mentioned on page 7 as the biographee on page 290 and updated the record.</p>
<p>In 13 cases, including this one, at least three of the five models agreed on a dedicated biography for the mention, but their choice differed from what was recorded in the reviewed data. For these 13 cases, we had Claude Fable 5.2 reread the original text and classify them. In five cases, the reviewed data were judged to be in error. We corrected the records following a ruling by the PI. In five other cases, the models proposed identifications for people mentioned by their bynames. All five identifications had been left undecided before the trial, one by a ruling of the PI and four during the check by Claude. Claude Fable 5.1 had checked three of those four cases. The PI has yet to issue a ruling on the remaining three cases. The following assessments are those of Claude Fable 5.2. In two cases, even after rereading the original text, Claude Fable 5.2 could not determine whether the existing record or the models’ proposed identification was correct. In the last case, it judged, in light of the original text, that the models that pointed to the same dedicated biography were in error. That dedicated biography is that of the biographee’s grandfather, and three of the five models had pointed to it. In the reviewed data, the person whose identity was in question has a provisional ID number.</p>
<h2>Re-examining the mentions on which the judgments differed</h2>
<p>In the first trial, the relatively inexpensive Claude Haiku 5.5 (hereafter Haiku) and GPT-6 Luna (hereafter Luna) chose the same dedicated biography for 204 of the 365 mentions. For a further 59 mentions, neither model found a dedicated biography. For the remaining 102, we had another model carry out the identification afresh.</p>
<p>The cost calculation depends on what counts as one item. We count each mention to be identified as one item, but we submit requests to each model one biography at a time. Only 102 of the 365 mentions (28%) required re-examination, but they were spread across 63 of the 98 biographies. When all the persons appearing in these 63 biographies were identified anew, the cost did not fall as much as initially expected. We therefore showed the re-examining model the full text of the biography so that it could refer to the context, and asked it to identify only the mentions on which the judgments of Haiku and Luna differed. For the other mentions in the same biography, the judgments of Haiku and Luna were used as they stood, and those mentions were not identified again. As a result, the re-examination covered not all 252 mentions contained in the 63 biographies but only the 102 on which the judgments differed.</p>
<p>When Claude Sonnet 5.5 (hereafter Sonnet) was asked from the start to identify all the mentions, the usage fee per mention was 0.033 dollars. When we compared Haiku’s and Luna’s judgments and had Sonnet re-examine only those 102 mentions, the average cost across all 365 mentions was 0.018 dollars per mention, including the usage fees for Haiku and Luna.</p>
<p>On these 102 mentions, Sonnet withheld judgment on 24 and Gemini 3.8 Flash (hereafter Flash) on 2. If the denominator also includes mentions for which the model withheld judgment, withholding judgment and choosing another person’s dedicated biography affect the agreement rate in the same way. In the next trial, therefore, we examined not only the number of matches but also what kinds of errors occurred.</p>
<h2>Comparison with higher-tier models</h2>
<p>For the 63 biographies containing mentions on which the judgments of Haiku and Luna differed (252 mentions of persons to be identified), we asked each company’s higher-tier model to identify all the mentions, and compared the results with those of the mid-tier models on the same 63 biographies.</p>
<p id="table-en-2" style="margin:1.35rem 0 .5rem"><strong>Table 2. Comparison of higher-tier and mid-tier models (63 biographies, 252 mentions)</strong></p>
<div tabindex="0" role="region" aria-labelledby="table-en-2" style="max-width:100%;overflow-x:auto">
<table aria-labelledby="table-en-2" style="min-width:26rem;overflow-wrap:normal;line-height:1.5">
<thead>
<tr><th scope="col">Model</th><th scope="col">Agreement rate</th><th scope="col">Per mention (USD)</th></tr>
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
<p>Claude Opus 5.5 had an agreement rate 1.2 percentage points higher than Sonnet’s and cost about 1.5 times as much per mention. GPT-6.2 Astra’s agreement rate was 5.1 percentage points higher than GPT-6.2 Sol’s, but Astra cost about 2.7 times as much per mention, and its agreement rate was comparable to those of the other companies’ mid-tier models. Google’s higher-tier model (Gemini 4 Argon) is no longer offered to new users, and it could not be run on any of the 63 biographies.</p>
<p>In addition, we had Claude Fable 5.2 identify only the 102 mentions on which the judgments of Haiku and Luna differed. On these 102 mentions, Claude Fable 5.2 had an agreement rate of 76.5%, 1 percentage point higher than Flash’s 75.5%, and cost about seven times as much as Flash.</p>
<p>In a trial of this size, no advantage in using the higher-tier models could be confirmed. Note that Claude Fable 5.2 is the model that was used to prepare the guidelines and prompts for these trials, and GPT-6.2 Astra is the model that was used to review this article.</p>
<h2>The PI’s examination of the identification results</h2>
<p>For the second trial, we used eight biographies that had been set aside and used neither in drawing up the guidelines nor in the first trial. At least two of the three researchers worked on each biography. The team consisted of the PI and two co-investigators who specialize in Mamluk history. For each biography, the researchers assigned to it independently marked mentions of people. We included all 74 mentions marked by at least one researcher in the identification task.</p>
<p>Next, with the model names hidden and the order of the answers shuffled for each mention, the PI checked the proposed identifications. When there were several proposals for a mention, she consulted sources such as the candidates’ biographies to reach a decision. She ultimately withheld judgment on five mentions. For the remaining 69, we compared the results of each method with her judgments.</p>
<p id="table-en-3" style="margin:1.35rem 0 .5rem"><strong>Table 3. Comparison with the PI’s judgments (8 biographies, 69 mentions for which the PI reached a decision)</strong></p>
<div tabindex="0" role="region" aria-labelledby="table-en-3" style="max-width:100%;overflow-x:auto">
<table aria-labelledby="table-en-3" style="min-width:35rem;overflow-wrap:normal;line-height:1.5">
<thead>
<tr><th scope="col">Method of identification</th><th scope="col">Agreed</th><th scope="col">Misidentified</th><th scope="col">Missed</th><th scope="col">Other</th><th scope="col">Agreement rate</th></tr>
</thead>
<tbody>
<tr><th scope="row">Haiku alone</th><td>63</td><td>1</td><td>2</td><td>3</td><td>91.3%</td></tr>
<tr><th scope="row">Luna alone</th><td>65</td><td>0</td><td>1</td><td>3</td><td>94.2%</td></tr>
<tr><th scope="row">Haiku and Luna, with Sonnet</th><td>66</td><td>0</td><td>1</td><td>2</td><td>95.7%</td></tr>
<tr><th scope="row">Haiku and Luna, with Flash</th><td>67</td><td>1</td><td>1</td><td>0</td><td>97.1%</td></tr>
</tbody>
</table>
</div>
<p style="font-size:.91em;line-height:1.65;color:var(--muted)">Figures other than the agreement rate are numbers of mentions. In the bottom two rows, Sonnet or Flash re-examined a mention only when the judgments of Haiku and Luna did not agree. “Misidentified” refers to cases in which the mention was linked to the wrong dedicated biography, and “missed” to cases in which the relevant dedicated biography was not found. “Other” includes cases in which a model withheld judgment or confused one judgment category with another.</p>
<p>The PI made these judgments after seeing the answers of the models under evaluation. If several models made the same error and the PI also overlooked it during the check, the result would count as a match in Table 3. For 12 of the 74 mentions, she had independently attempted an identification before seeing the models’ answers. In three of these cases, after seeing the answers, she read another biography suggested by the models and revised her initial judgment. Given these instances in which the models’ answers influenced the PI’s judgments, the agreement rates in Table 3 cannot be taken at face value as measures of accuracy on previously unseen biographies.</p>
<p>In light of this result, we decided to adopt Sonnet for the re-examination in future identification work. We did so because, although the method using Flash matched the PI’s judgments in one more case, the method using Sonnet produced no misidentifications in this trial. For example, if we mistook the Ibn Fahd in the opening passage for a family member one generation earlier or later, the database would retain a teacher–student relationship that the source does not record. We therefore considered this type of error serious.</p>
<h2>Searching again when no dedicated biography was found</h2>
<p>The bottom two rows of Table 3 show the same missed mention. Neither Haiku nor Luna found the dedicated biography. Because the two models agreed, the mention was excluded from re-examination. To check this result, we asked another model (GPT-6.2 Sol) to run a repeat search, and it found the relevant dedicated biography.</p>
<p>On the basis of this case, we decided to conduct a repeat search whenever neither model finds a dedicated biography. Is verification also necessary, then, when both models have chosen the same dedicated biography? To verify an identification, we show another model several candidate biographies without revealing either model’s answer. We ask it to choose the relevant biography. We then check whether it chose the same biography as the first two models. In the second trial, we carried out this verification on the 37 mentions for which the identification results of the two models agreed, and there were no corrections. In the first trial, however, the two models chose the same dedicated biography for 204 mentions, and in 9 of those cases their choice differed from the reviewed data. We think further study is needed to decide whether to verify every identification on which the two models agree.</p>
<h2>Cost of identifying and verifying about 120,000 mentions</h2>
<p>We estimated the overall cost on the basis of the usage fees incurred in the second trial when Sonnet was combined with Haiku and Luna. We considered two scenarios that differ in the scope of verification. Both include a repeat search whenever neither model finds a dedicated biography. The difference lies in whether another model also compares candidates when both models select the same dedicated biography.</p>
<p id="table-en-4" style="margin:1.35rem 0 .5rem"><strong>Table 4. Difference in API usage fees according to the scope of verification (about 120,000 mentions; 1 US dollar = 160 yen)</strong></p>
<div tabindex="0" role="region" aria-labelledby="table-en-4" style="max-width:100%;overflow-x:auto">
<table aria-labelledby="table-en-4" style="min-width:28rem;overflow-wrap:normal;line-height:1.5">
<thead>
<tr><th scope="col">Scope of verification</th><th scope="col">Overall rough estimate (USD)</th><th scope="col">In yen</th></tr>
</thead>
<tbody>
<tr><th scope="row">Repeat search plus candidate comparison limited to identifications made by Sonnet</th><td>approx. 2,700</td><td>approx. 430,000 yen</td></tr>
<tr><th scope="row">Repeat search plus candidate comparison for all identifications</th><td>approx. 4,300</td><td>approx. 690,000 yen</td></tr>
<tr><th scope="row">For reference: identification only (no verification)</th><td>approx. 1,400</td><td>approx. 220,000 yen</td></tr>
</tbody>
</table>
</div>
<p style="font-size:.91em;line-height:1.65;color:var(--muted)">The rough estimate for each method was converted into yen. The unit prices were checked against each company’s official price list on 18 December 2026. The estimates exclude personnel costs, the cost of extracting personal names and similar information from the text, and the cost of processing place names, events and related information.</p>
<p>The reviewed biographies had about 17 mentions per 1,000 characters of text. Applying this ratio to the roughly 7.14 million characters of the whole work gives about 120,000 mentions. This number, however, is a rough estimate. The reviewed biographies are skewed toward short entries, and the density of mentions may differ in long biographies. We based the cost estimate solely on the actual fees incurred for eight biographies. In long biographies that list the names of dozens of teachers, the cost per mention may also change.</p>
<p>We do not yet have an estimate of the time required for the PI’s check. The PI spent about 20 minutes in total examining 14 mentions individually. We did not measure how long it took to check the remaining 60. In future, we would like to record the time spent checking the original text and the number of identifications revised as a result, including in cases where the judgments agree.</p>
<h2>Summary of the two trials</h2>
<p>Table 5 summarizes the differences between the two trials described in this article.</p>
<p id="table-en-5" style="margin:1.35rem 0 .5rem"><strong>Table 5. The two trials compared</strong></p>
<div tabindex="0" role="region" aria-labelledby="table-en-5" style="max-width:100%;overflow-x:auto">
<table aria-labelledby="table-en-5" style="min-width:39rem;overflow-wrap:normal;line-height:1.5">
<thead>
<tr><th scope="col">Item</th><th scope="col">First trial</th><th scope="col">Second trial</th></tr>
</thead>
<tbody>
<tr><th scope="row">Period</th><td>4–8 December 2026</td><td>14–17 December 2026</td></tr>
<tr><th scope="row">Aim</th><td>To compare how the agreement rate and the usage fees change with the model and with the way models are combined</td><td>To test the chosen combination on biographies not used in drawing up the guidelines, and to estimate the cost including verification</td></tr>
<tr><th scope="row">Material</th><td>98 reviewed biographies, 365 mentions</td><td>8 biographies used neither in drawing up the guidelines nor in the first trial, 74 mentions</td></tr>
<tr><th scope="row">How mentions were selected</th><td>The mentions registered in the reviewed data were used</td><td>For each biography, at least two of the three researchers (the PI and two co-investigators) independently marked mentions. All mentions marked by at least one researcher were included.</td></tr>
<tr><th scope="row">Standard of comparison</th><td>The registered content of the reviewed data at the time of the trial</td><td>The PI’s judgments after checking the models’ answers</td></tr>
<tr><th scope="row">What was compared</th><td>The results of the three companies’ models used singly, and the method of having another model re-examine the mentions on which the judgments of Haiku and Luna differed (Tables 1 and 2)</td><td>Two methods that combine Haiku and Luna with Sonnet or with Flash (Table 3)</td></tr>
<tr><th scope="row">Verification by another model</th><td>Not carried out</td><td>Candidate comparison and repeat search were carried out</td></tr>
<tr><th scope="row">Results obtained</th><td>We settled on a method that retains Haiku’s and Luna’s judgments unchanged when they agree and refers only cases of disagreement to another model for re-examination. We could not confirm any advantage to using higher-tier models. We corrected five records in the reviewed data.</td><td>We decided to adopt Sonnet for the re-examination and to conduct a repeat search whenever neither model finds a dedicated biography. The cost for all mentions was estimated (Table 4)</td></tr>
<tr><th scope="row">Points to note</th><td>The registered content used as the standard itself contained errors</td><td>The PI made the judgments used for comparison after seeing the models’ answers. The trial covered only 8 biographies.</td></tr>
</tbody>
</table>
</div>
<h2>Trial conditions and limitations</h2>
<p>In the comparison conducted on 4–8 December 2026, we gave all models the same guidelines and prompts. They could search for personal names, check genealogies, consult the preceding and following entries, read the text, run full-text searches and consult the authority tables. Because the guidelines and prompts were revised ahead of the trial of 14–17 December, the agreement rates of the two trials cannot be compared directly. The API usage fees for the second trial, including the verification for both methods, came to 4.80 dollars in total.</p>
<p>Tables 1 and 2 compare the models’ results with the records as they stood at the time of the trial. We subsequently revised the conventions for identifying members of the Ibn Fahd family and amended the records for three mentions in the first trial. Using the revised records for comparison leaves the ranking of the models unchanged.</p>
<p>The guidelines, the prompts and the search functions were all prepared using Claude. The wording is easy for Anthropic’s models to interpret, and we cannot rule out the possibility that this gave those models an advantage in the comparison. In the first trial, the model with the highest agreement rate was Google’s Gemini 3.8 Flash, but the method adopted includes Anthropic’s Haiku and Sonnet. Anthropic’s models may have understood the guidelines and prompts better than the other models did. This may have influenced our choice, so we note it here as a limitation of the trials.</p>
<h2>Acknowledgments</h2>
<p>The PI and the two co-investigators, Takao Ito (Kobe University) and Erina Ota-Tsukada (The University of Tokyo), marked mentions of people in the eight biographies used in the second trial. We thank both co-investigators for this work.</p>
<h2>Use of generative AI</h2>
<p>We used Claude Fable 5.2 and Claude Opus 5.5 to prepare the guidelines and prompts, develop the search functions and write programs to run the trials and tally the results. We also used these two models to carry out the tallying itself and to draft this article. We used GPT-6.2 Astra to review the article. The researchers decided which identifications to accept and what corrections to make to the records.</p>
<p>This English version was translated from the Japanese version by Claude Fable 5.2 and checked by the author.</p>
<div style="border-top:1px solid var(--line);margin-top:2rem;padding-top:1rem;font-size:.9em;color:var(--muted)">
<p>This work was supported by JSPS KAKENHI Grant Number JP26K00196.<br>© 2026 Wakako Kumakura. This work is licensed under a Creative Commons Attribution 4.0 International License (<a rel="license" href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>).</p>
</div>
</div>
