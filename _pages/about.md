---
permalink: /
redirect_from:
  - /about/
  - /about.html
---
{% include base_path %}
<style>
  .stack { display: grid; gap: 20px; }
</style>

<!-- 1. 맨 위 카드: 사진, 이름, 링크 (링크 주소는 _config.yml의 author 부분에서 가져옵니다) -->
<div class="c hero">
  <img src="{{ base_path }}/images/{{ site.author.avatar }}" alt="{{ site.author.name }}">
  <div>
    <h1>{{ site.author.name }}<span class="ko" style="font-size:.6em;color:#666;font-weight:600;margin-left:10px">백형태</span></h1>
    <div class="pos en">Postdoctoral Researcher · Department of Mathematics<br>Jeonbuk National University, Jeonju, Korea</div>
    <div class="pos ko">전북대학교 수학과 박사후연구원</div>
    <a class="pill" href="mailto:{{ site.author.email }}"><span class="en">Email (JBNU)</span><span class="ko">이메일 (전북대)</span></a>
    <a class="pill" href="mailto:{{ site.author.email2 }}"><span class="en">Email (Gmail)</span><span class="ko">이메일 (Gmail)</span></a>
    <a class="pill" href="{{ base_path }}/files/CV_Hyungtae_Baek.pdf">CV (PDF)</a>
    <a class="pill" href="{{ site.author.arxiv }}">arXiv</a>
    <a class="pill" href="{{ site.author.googlescholar }}">Google Scholar</a>
    <a class="pill" href="{{ site.author.orcid }}">ORCID</a>
    <a class="pill" href="{{ site.author.researchgate }}">ResearchGate</a>
  </div>
</div>

<!-- ========== 영어 (English) ========== -->
<div class="en stack">
<div class="g2">

<div class="c" markdown="1">
<h2 class="t">Research interests</h2>
<span class="pill n">Multiplicative ideal theory</span>
<span class="pill n">Representation theory</span>

<h2 class="t" style="margin-top:24px">About me</h2>

I am a postdoctoral researcher in the Department of Mathematics at Jeonbuk National University, Jeonju, Korea.
I received my Ph.D. in Mathematics from Kyungpook National University in August 2026 under the supervision of Prof. Jung Wook Lim.

My research lies in commutative algebra, mainly **multiplicative ideal theory**: in particular Anderson rings, star-operations and $w$-Hilbert domains.
More recently, I have also been working on **representation theory**, in particular on modules over a nil-DAHA of type $(C_1^{\vee},C_1)$.
More details can be found on the [Research](/research/) page.

</div>

<div class="c news" markdown="1">
<h2 class="t">News</h2>

* **Oct 2026** Started as a postdoctoral researcher at Jeonbuk National University.
* **Aug 2026** Received my Ph.D. in Mathematics from Kyungpook National University.
* **Aug 2026** New preprint on a nil-DAHA of type $(C_1^{\vee},C_1)$ posted on [arXiv](https://arxiv.org/abs/2608.14299).
* **Jul 2026** Received the Outstanding Presenter Award at the 2026 KSCAM Conference.
* **Feb 2026** Visiting researcher at the University of Padova, Italy.
</div>

</div>
</div>

<!-- ========== 한국어 (Korean) ========== -->
<div class="ko stack">
<div class="g2">

<div class="c" markdown="1">
<h2 class="t">연구 분야</h2>
<span class="pill n">곱셈적 아이디얼 이론</span>
<span class="pill n">표현론</span>

<h2 class="t" style="margin-top:24px">소개</h2>

저는 전북대학교 수학과 박사후연구원입니다.
2026년 8월 경북대학교에서 임정욱 교수님의 지도로 수학 박사학위를 받았습니다.

주된 연구 분야는 가환대수학(commutative algebra), 그중에서도 **곱셈적 아이디얼 이론(multiplicative ideal theory)**으로, 앤더슨 환(Anderson ring), 별연산(star-operation), $w$-힐베르트 정역($w$-Hilbert domain) 등을 연구하고 있습니다.
최근에는 **표현론(representation theory)**, 특히 $(C_1^{\vee},C_1)$ 형 nil-DAHA 위의 가군(module)에 대해서도 연구하고 있습니다.
자세한 내용은 [Research](/research/) 페이지에서 보실 수 있습니다.

</div>

<div class="c news" markdown="1">
<h2 class="t">소식</h2>

* **2026년 10월** 전북대학교 수학과 박사후연구원으로 부임
* **2026년 8월** 경북대학교 수학 박사학위 취득
* **2026년 8월** $(C_1^{\vee},C_1)$ 형 nil-DAHA에 관한 새 논문 [arXiv](https://arxiv.org/abs/2608.14299) 공개
* **2026년 7월** 2026 KSCAM 학술대회 우수발표상 수상
* **2026년 2월** 이탈리아 파도바 대학교 방문연구원
</div>

</div>
</div>

<!-- 4. 아래 카드: 최근 논문 3개 (논문 파일에서 자동으로 가져옵니다) -->
<div class="c">
  <h2 class="t"><span class="en">Recent papers</span><span class="ko">최근 논문</span></h2>
  {% assign recent = site.papers | sort: "date" | reverse %}
  {% for post in recent limit: 3 %}
    <div class="pp"><span class="tag {{ post.paper_status }}">{{ post.paper_status | capitalize }}</span>{% if post.citation %}{{ post.citation }}{% else %}{{ post.title }}{% endif %} <a href="{{ base_path }}{{ post.url }}">[detail]</a></div>
  {% endfor %}
  <a href="{{ base_path }}/papers/" style="font-weight:600;font-size:14px"><span class="en">See all papers &rarr;</span><span class="ko">전체 논문 보기 &rarr;</span></a>
</div>
