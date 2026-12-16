<h2 id="publications" class="publications-heading">Research Papers{% if site.google_scholar %} <span class="paper-heading-link">&#91;<a href="{{ site.google_scholar }}" target="_blank" rel="noopener">Google Scholar</a>&#93;</span>{% endif %}</h2>

<div class="publications">
<ol class="bibliography">

{% for paper in site.data.publications.main %}
<li class="paper">
<div class="pub-row">
  <div class="col-sm-9">
    <div class="title">{% if paper.page %}<a href="{{ paper.page }}" target="_blank" rel="noopener">{{ paper.title }}</a>{% else %}{{ paper.title }}{% endif %}</div>
    <div class="author">{{ paper.authors }}</div>
    <div class="periodical">{{ paper.conference }}</div>
    <div class="links">
      {% if paper.bib %}<button type="button" class="paper-btn" aria-expanded="false" aria-controls="bib-{{ forloop.index }}" onclick="togglePaperBox(this, 'bib-{{ forloop.index }}')">bib</button>{% endif %}
      {% if paper.abstract %}<button type="button" class="paper-btn" aria-expanded="false" aria-controls="abstract-{{ forloop.index }}" onclick="togglePaperBox(this, 'abstract-{{ forloop.index }}')">abstract</button>{% endif %}
      {% if paper.pdf %}<a class="paper-btn" href="{{ paper.pdf }}" target="_blank" rel="noopener">pdf</a>{% endif %}
      {% if paper.arxiv %}<a class="paper-btn" href="{{ paper.arxiv }}" target="_blank" rel="noopener">arXiv</a>{% endif %}
      {% if paper.code %}<a class="paper-btn" href="{{ paper.code }}" target="_blank" rel="noopener">code</a>{% endif %}
      {% if paper.notes %}<span class="paper-notes">{{ paper.notes }}</span>{% endif %}
    </div>
    {% if paper.bib %}<pre id="bib-{{ forloop.index }}" class="paper-box">{{ paper.bib | strip | escape }}</pre>{% endif %}
    {% if paper.abstract %}<div id="abstract-{{ forloop.index }}" class="paper-box">{{ paper.abstract | strip | escape }}</div>{% endif %}
  </div>
</div>
</li>
{% endfor %}

</ol>
</div>

<style>
  .paper-heading-link { font-size: 15px; font-weight: normal; }
  .publications ol.bibliography li.paper { min-height: 0; margin-bottom: 1.4rem; }
  .publications ol.bibliography li.paper .col-sm-9 { padding-left: 0; padding-right: 0; }
  .publications ol.bibliography li.paper .title { font-weight: bold; }
  .publications ol.bibliography li.paper .title,
  .publications ol.bibliography li.paper .author,
  .publications ol.bibliography li.paper .periodical { color: #222222; }
{% if site.auto_dark_mode %}
  @media (prefers-color-scheme: dark) {
    .publications ol.bibliography li.paper .title,
    .publications ol.bibliography li.paper .author,
    .publications ol.bibliography li.paper .periodical { color: #eeeff0; }
  }
{% endif %}
  .publications ol.bibliography li.paper .title a { font-weight: normal; }
  .publications .paper-btn {
    display: inline-block;
    margin: 5px 4px 0 0;
    padding: 2px 11px;
    border: 0;
    border-radius: 999px;
    background: rgba(128, 128, 128, 0.16);
    color: inherit;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
    font-size: 12px;
    line-height: 1.6;
    text-decoration: none;
    cursor: pointer;
  }
  .publications .paper-btn:hover,
  .publications .paper-btn[aria-expanded="true"] { background: rgba(128, 128, 128, 0.34); }
  .publications .paper-notes { margin-left: 4px; color: #c0392b; font-style: italic; font-weight: bold; }
  .publications .paper-box {
    display: none;
    margin: 8px 0 0;
    padding: 10px 12px;
    border: 0;
    border-left: 3px solid rgba(128, 128, 128, 0.4);
    border-radius: 0;
    background: rgba(128, 128, 128, 0.08);
    color: inherit;
    font-size: 14px;
    line-height: 1.5;
    text-align: left;
  }
  .publications .paper-box.open { display: block; }
  .publications pre.paper-box { max-width: none; font-size: 12px; white-space: pre-wrap; word-break: break-word; }
</style>

<script>
  function togglePaperBox(button, id) {
    var box = document.getElementById(id);
    if (!box) { return; }
    var isOpen = box.classList.toggle("open");
    button.setAttribute("aria-expanded", isOpen ? "true" : "false");
  }
</script>
