---
permalink: /
title: "Hi, I'm Miriam!"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
<br>
I'm an Assistant Professor (Juniorprofessorin) at [University of Konstanz](https://www.polver.uni-konstanz.de/ag-social-computing/).

In my lab, we develop computational approaches to analyze harmful content online, such as **violent language or abusive behavior**. I analyze large-scale text data with **Natural Language Processing (NLP)**, identify patterns, and combine these with **experimental studies** to see how we can connect results from language models with real-world behavior. 

My current projects focus on: 
- **validating algorithmic harm detection with psychological assessment** (for instance, if we detect hate speech, do people actually feel bad when they read it?)
- understanding how people perceive and react to online **attacks on scientists**
- tracking **how hate speech moves** from fringe to more mainstream communities
- child safety on TikTok and AI companions for children and adolescents


I was previously a visiting postdoc at the [Digital Emotions Lab](https://www.amitgoldenberg.com) at **Harvard Business School** and a postdoctoral researcher at [LINK Lab](https://link.soc.northwestern.edu/about-us/) at **Northwestern University**.
I received my PhD from **Technical University of Munich** ([Computational Social Science Lab](https://www.hfp.tum.de/css/startseite/)). I hold three undergraduate degrees in Psychology, Political Science, and History, and a master's degree in Criminology.

I have been a visiting researcher at **University of Michigan**, **University of Cambridge**, and the **Auschwitz Institute** for the Prevention of Mass Atrocities in New York City.

Updates
------

{% assign pinned_updates = site.data.updates | where: "pinned", true %}
{% for update in pinned_updates %}
📌 **Pinned** {{ update.date }}<br>
{{ update.content }}
{: .notice--primary .pinned-update}

{% endfor %}
{% assign recent_updates = site.data.updates | where_exp: "u", "u.pinned != true" %}
{% for update in recent_updates limit:5 %}
{{ update.date }}<br>
{{ update.content }}

{% endfor %}
[...](/updates/)




Selected Publications
------

{% assign featured_pubs = site.data.publications | where: "featured", true %}
{% for pub in featured_pubs %}
- **[{{ pub.title }}]({{ pub.url }})**<br>
  {{ pub.authors }} ({{ pub.year }})<br>
  {{ pub.venue }}
{% endfor %}

[See all publications](/publications/)

------

Talks
------

{% for talk in site.data.talks limit:5 %}
- {{ talk.authors }} ({{ talk.date }}). *{{ talk.title }}.* {{ talk.venue }}.
{% endfor %}

[...](/talks/)


About Me
------

If I were to visit your city, you'd find me exploring a local bookshop for my next book club pick, then settling into a cozy coffee shop, or joining a salsa or bachata social.

I'm one of the deputy chairs at [Genocide Alert](https://www.genocide-alert.de/about/), a German human rights organization that advocates for the effective prevention and punishment of grave human rights violations such as genocide and crimes against humanity.

My work and studies have been supported by the [German Academic Scholarship Foundation](https://www.studienstiftung.de/en/), the [German Business Foundation](https://www.sdw.org), and the [Bavarian Research Institute for Digital Transformation](https://en.bidt.digital).