---
layout: note
title: "What We Saw in Hamburg and What We Changed"
lang: en
date: 2026-12-23
author: "Wakako Kumakura"
topic: "Workshop (English)"
summary: "How would we catch a case of mistaken identity in a teacher–student relationship? A joint workshop in Hamburg helped us work out how to check the data we had drawn from some 4,300 biographies."
permalink: /notes/hamburg-workshop-2026-en/
---

<div lang="en" markdown="block">

<a lang="ja" hreflang="ja" href="{{ '/notes/hamburg-workshop-2026-ja/' | relative_url }}">日本語で読む</a>

On 21 and 22 November 2026, we held a joint workshop at the University of Hamburg with the team behind [The Evolution of Islamic Societies (c. 600–1600 CE)](https://eis1600.github.io/) (EIS1600), led by Maxim Romanov. Like us, the EIS1600 researchers study premodern Arabic biographical dictionaries.

Wakako Kumakura, Jun Ogawa and Toru Miura represented our KAKENHI-funded project, *Comparative Studies on Arab-Islamic Social Networks Based on Integrated Biographical Databases*.

What did those two days in Hamburg prompt us to reconsider? By the time we returned to Japan a few days later, we had decided to make changes in three areas. Here we look at how we record the data, how we use AI and where human judgement matters most.

## Why we organised the workshop

We are building a dataset from *al-Ḍawʾ al-lāmiʿ* (*The Shining Light*), a biographical dictionary compiled by al-Sakhāwī (d. 902/1497). We work through its roughly 14,000 biographies, recording personal names, place names and offices held. We also trace relationships between individuals. Who, for instance, were the teachers of the subject of a given biography?

By the time we left for Hamburg, we had already processed some 4,300 biographies. An AI model from one company drafted a record for each biography, and a model from another company reviewed it. Wherever the two disagreed, a member of our team made the final decision.

It took about four months of trial and error from the start of the project to settle on this procedure. By the summer break, the work was moving along at a good pace. Still, one question kept nagging at us.

Could we trust the dataset we were building?

Suppose we mistook a teacher named in a biography for someone else of the same name. Our data would then show a teacher–student relationship for which the source offered no evidence. How often would our review process catch such a mistake? If we later had doubts about a particular relationship, could we find the biography and the exact passage that had led us to link the two people?

The EIS1600 team works with the same body of sources on a much larger scale. How did they deal with these problems? We wanted to hear from them directly, both to see where our work overlapped and to understand what was distinctive about our own project.

There was one other matter we wanted to discuss. The weak yen had driven up the cost of using commercial AI services. We wondered whether running a large language model (LLM) on our own computers might allow us to continue the work after our grant ran out.

## Workshop programme

**Day 1 (21 November)**

1. Konrad Hirschler introduced the research project on audition certificates (*samāʿ*) and its online platform.
2. Hamid Reza Hakimi presented his research on grain prices.
3. After lunch, Wakako Kumakura presented our project.

**Day 2 (22 November)**

1. Toru Miura presented his research.
2. Jun Ogawa reported on the accuracy of locally run LLMs.
3. After lunch, Alicia González Martínez gave a presentation on optical character recognition (OCR).
4. General discussion.

The discussions after each presentation took us into the details of how we worked. What formats did we use to record our data? Which AI models did we use for which tasks? How accurate were the results, and what did they cost?

Throughout the two-day workshop, Maxim Romanov offered thoughtful and constructive comments on every presentation, drawing on his extensive expertise in the field. Our project, in particular, benefited greatly from his advice on both methodological and technical matters, informed by his many years of experience in working with Arabic historical sources in digital form.

The three changes to our project described below were all prompted by his advice.

## 1. How we record the data

Until then, we had recorded the information we extracted from each biography in a separate TEI XML file. Widely used in the humanities, TEI XML allows for a great deal of precision and detail. In our case, however, the files grew quite large. Reading and correcting them by hand took time, as did processing them in batches by computer.

Romanov suggested using OpenITI mARkdown for the source text and recording the information we extracted from it in a format called YAML. OpenITI mARkdown is a lightweight markup language used in the OpenITI corpus, a large collection of classical Arabic texts. Short tags mark the relevant passages in the text, as shown in Figure 1.

We decided to try it out before returning to Japan.

{% assign ws_image = site.static_files | where: "path", "/assets/images/hamburg-2026/AIND-D00360.webp" | first %}
{% if ws_image %}
<figure style="margin:1.6em 0">
  <a href="{{ ws_image.path | relative_url }}" aria-label="Open Figure 1 at full size"><img src="{{ ws_image.path | relative_url }}" alt="The Arabic text of Ibrāhīm’s biography appears above a table of mentions. The entries for m3, Fakhr al-Dīn, and m5, his father, share the same person ID." loading="lazy" style="display:block;width:100%;height:auto"></a>
  <figcaption style="font-size:.9em;line-height:1.6;margin-top:.7em">Figure 1. Detail of the AINet-DB viewer for entry AIND-D00360. In the Arabic text, “Fakhr al-Dīn” (m3) and “his father” (m5) both refer to the father of Ibrāhīm, the subject of the biography. The “Mentions” table below the text assigns the same person ID (AIND-D11146) to both.</figcaption>
</figure>
{% else %}
<figure style="margin:1.6em 0">
  <div style="background:#14171c;color:#fafafa;padding:1em;border-radius:5px">
    <div style="font:600 .9em system-ui">AIND-D00360</div>
    <p dir="rtl" lang="ar" class="ar" style="margin:.7em 0;font-size:1.35em;line-height:2.2">إبراهيم سعد الدين بن <span style="border-bottom:3px solid #b59cff"><sup dir="ltr" style="color:#c8b3ff;font:600 .63em system-ui">m3</sup> فخر الدين</span> القبطي <span style="border-bottom:3px solid #ed9358"><sup dir="ltr" style="color:#ffb67b;font:600 .63em system-ui">m5</sup> أبوه</span> والمعروف بابن السكر والليمون …</p>
    <div style="overflow-x:auto">
      <table style="margin:0;color:inherit;font-size:.95em" aria-label="Selected mentions">
        <thead><tr><th scope="col">Label</th><th scope="col">Text</th><th scope="col">Person ID</th></tr></thead>
        <tbody>
          <tr><th scope="row" style="color:#c8b3ff">m3</th><td lang="ar" dir="rtl" class="ar">فخر الدين</td><td style="white-space:nowrap">AIND-D11146</td></tr>
          <tr><th scope="row" style="color:#ffb67b">m5</th><td lang="ar" dir="rtl" class="ar">أبوه</td><td style="white-space:nowrap">AIND-D11146</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <figcaption style="font-size:.9em;line-height:1.6;margin-top:.7em">Figure 1. Selected text and two rows of the “Mentions” table transcribed from the AINet-DB viewer (AIND-D00360). In the Arabic text, “Fakhr al-Dīn” (m3) and “his father” (m5) both refer to the father of Ibrāhīm, the subject of the biography. The “Mentions” table below the text assigns the same person ID (AIND-D11146) to both.</figcaption>
</figure>
{% endif %}

Besides the smaller files, three features of this approach appealed to us.

First, **we could read each item in context**. A misreading can be hard to spot in a table of values extracted from a text. Suppose, for instance, that we wanted to check who “his father” refers to in the table at the bottom of Figure 1. We could simply find the corresponding label, m5, in the text above and reread the words on either side.

Second, **we could adapt the tags to our research questions**. In our work with TEI, we had sometimes stretched the definition of a tag to accommodate what we wanted to record. Our colleagues regarded the OpenITI mARkdown tag set as a guide that researchers could extend to suit their purposes. We decided to keep the tags we needed as simple as possible so that we could convert them automatically into other formats.

Third, **we could export relationships between people as triples**. Our colleagues suggested recording each relationship as a triple consisting of a subject, a predicate and an object. For example, the statement that a scholar studied under Ibn Ḥajar could be represented in a single row as ⟨the scholar’s ID⟩ ⟨studied under⟩ ⟨Ibn Ḥajar’s ID⟩.

This makes the data easy to work with in network analysis software and spreadsheets. It will also help when we come to publish the dataset as Linked Open Data. We chose YAML for the master records we read and edit every day. From these we can export triples as needed.

## 2. Rethinking how we use AI

In our original procedure, the two AI models had distinct roles. One drafted each record and the other acted as its editor. In our most recent batch, the proportion of items that still contained errors after review had fallen below 1%. We found 17 such items out of 2,269 (0.75%).

One difficulty remained. The second model saw the first model’s draft before making its own assessment. If the first model had left something out altogether, the second might well miss it too.

Romanov suggested giving models from different companies the same task without letting either see the other’s answer. Models from the same company might make similar mistakes. A model from another company might pick up something the first had missed. We could then compare their answers and ask a member of the team to review only the cases where they disagreed.

He also advised us to avoid asking a model to do everything at once.

We had been using a single prompt to ask a model to extract personal names, place names and years from a biography, identify the individuals mentioned and describe the relationships between them. He suggested breaking the task into stages. First, pick out the names of people and places. Next, establish which individuals and places those names refer to. Only then would we tackle more complex annotations, such as the relationships between individuals.

We revised our procedure to incorporate both suggestions. We decided to run trials before choosing how many providers’ models to use at each stage.

## 3. The role of human judgement

Where, then, would our time be best spent?

We had been asking graduate students to extract each biography from the source text and pass it to an AI model to produce a draft record. Although the students handled every biography individually, this division of labour gave them little opportunity to check the resulting records against the Arabic text.

Where the models disagree, or where none can offer a confident answer, someone needs to read the passage closely and decide what the text warrants. This, we felt, was where we should be spending our time.

Consulting the source for each case takes time. To make room for that work, our first priority was to limit the number of cases that needed human review. We also began building a review screen with colour-coded markers in the text so that reviewers could see at a glance which passages needed their attention.

## What we took away from Hamburg

Let us return to the question of who studied with whom. Suppose we ask several AI models to read the same biography independently. Do they all identify the same person as the teacher? If they disagree, we need to reread the passage in context. This is precisely when we want to be able to go straight from the record to the relevant lines of the Arabic text.

We already have data from some 4,300 biographies. For us, the most valuable outcome of those two days in Hamburg was a clearer sense of how to go back and check the work we had done.

*We plan to discuss locally run LLMs, model accuracy and costs in a separate post.*

## Acknowledgements

We are deeply grateful to the EIS1600 team for welcoming us so warmly in Hamburg and for setting aside both Saturday and Sunday to work with us. They generously shared what they have learnt from working with Arabic biographical dictionaries in digital form. We particularly valued the chance to compare notes with colleagues who work on the same sources. Our conversations ranged from how to record the details of a single passage to what it actually costs to use AI in our research.

We are especially grateful to Maxim Romanov for listening so carefully to our questions and offering practical advice on how to check our records against the Arabic text and use several AI models to spot omissions. We warmly thank Alicia González Martínez and Hamid Reza Hakimi for all the work they put into preparing and running the workshop, and Konrad Hirschler for taking the time to join us.

This work was supported by JSPS KAKENHI Grant Number JP26K00196.

</div>
