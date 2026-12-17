---
permalink: /
redirect_from:
  - /about/
  - /about.html
---
{% include base_path %}
<!-- 1. 맨 위 카드: 사진, 이름, 링크 (링크 주소는 _config.yml의 author 부분에서 가져옵니다) -->
<div class="c hero">
  <img src="{{ base_path }}/images/{{ site.author.avatar }}" alt="{{ site.author.name }}">
  <div>
    <h1>{{ site.author.name }}</h1>
    <div class="pos">Postdoctoral Researcher · Department of Mathematics<br>Jeonbuk National University, Jeonju, Korea</div>
    <a class="pill" href="mailto:{{ site.author.email }}">Email (JBNU)</a>
    <a class="pill" href="mailto:{{ site.author.email2 }}">Email (Gmail)</a>
    <a class="pill" href="{{ base_path }}/files/CV_Hyungtae_Baek.pdf">CV (PDF)</a>
    <a class="pill" href="{{ site.author.arxiv }}">arXiv</a>
    <a class="pill" href="{{ site.author.googlescholar }}">Google Scholar</a>
    <a class="pill" href="{{ site.author.orcid }}">ORCID</a>
    <a class="pill" href="{{ site.author.researchgate }}">ResearchGate</a>
  </div>
</div>

<div class="g2">

<!-- 2. 왼쪽 카드: 소개 -->
<div class="c" markdown="1">
<h2 class="t">Welcome to my homepage</h2>

I am a postdoctoral researcher in the Department of Mathematics at Jeonbuk National University, Jeonju, Korea.
I received my Ph.D. in Mathematics from Kyungpook National University in August 2026 under the supervision of Prof. Jung Wook Lim.

My research lies in commutative algebra, mainly **multiplicative ideal theory**: in particular Anderson rings, star-operations and $w$-Hilbert domains.
More recently, I have also been working on **representation theory**, in particular on modules over a nil-DAHA of type $(C_1^{\vee},C_1)$.
More details can be found on the [Research](/research/) page.

<h2 class="t" style="margin-top:24px">Research interests</h2>
<span class="pill n">Multiplicative ideal theory</span>
<span class="pill n">Representation theory</span>
<span class="pill n">Homological algebra</span>
</div>

<!-- 3. 오른쪽 카드: News (새 소식은 맨 위에 한 줄씩 추가하면 됩니다) -->
<div class="c news" markdown="1">
<h2 class="t">News</h2>

* **Oct 2026** Started as a postdoctoral researcher at Jeonbuk National University.
* **Aug 2026** Received my Ph.D. in Mathematics from Kyungpook National University.
* **Aug 2026** New preprint on a nil-DAHA of type $(C_1^{\vee},C_1)$ posted on [arXiv](https://arxiv.org/abs/2608.14299).
* **Jul 2026** Received the Outstanding Presenter Award at the 2026 KSCAM Conference.
* **Feb 2026** Visiting researcher at the University of Padova, Italy.
</div>

</div>

<!-- 4. 아래 카드: 최근 논문 3개 (논문 파일에서 자동으로 가져옵니다) -->
<div class="c">
  <h2 class="t">Recent papers</h2>
  {% assign recent = site.papers | sort: "date" | reverse %}
  {% for post in recent limit: 3 %}
    <div class="pp"><span class="tag {{ post.paper_status }}">{{ post.paper_status | capitalize }}</span>{% if post.citation %}{{ post.citation }}{% else %}{{ post.title }}{% endif %} <a href="{{ base_path }}{{ post.url }}">[detail]</a></div>
  {% endfor %}
  <a href="{{ base_path }}/papers/" style="font-weight:600;font-size:14px">See all papers &rarr;</a>
</div>
