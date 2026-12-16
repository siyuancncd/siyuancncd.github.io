<!-- <h2 id="Selected publications" style="margin: 2px 0px -15px;">Selected Publications</h2> -->

<h2 id="Selected publications" style="margin: 12px 0px -15px; display: flex; align-items: center; gap: 10px; flex-wrap: wrap;">
  <span>Selected Publications</span>
  <a href="https://scholar.google.com/citations?user=Zck_72MAAAAJ&hl=en" target="_blank" rel="noopener noreferrer" style="display: inline-flex; align-items: center;">
    <img src="https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fscholar.google.com%2Fcitations%3Fuser%3DZck_72MAAAAJ%26hl%3Den&search=%3Ctd+class%3D%22gsc_rsb_std%22%3E%28%5B%5E%3C%5D%2B%29%3C%2Ftd%3E&replace=%241&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=google%20citations&cacheSeconds=3600" alt="Google Scholar citations" style="height: 20px; vertical-align: middle;">
  </a>
</h2>

/**Preprint**/

<div class="preprint-card">
  <strong><a href="https://arxiv.org/abs/2605.24475">Robust Fuzzy Multi-view Learning under View Conflict</a></strong>, <strong>Siyuan Duan</strong>, Yuan Sun, Dezhong Peng, Yingke Chen, Xi Peng, Peng Hu#, arXiv'2026. (Submitted to TPAMI)
</div>

/**Publicated**/


<div class="Selected publications">

<ol class="bibliography">
  <!-- Preprint Entry (Static) -->
  <!-- <li style="margin-bottom: 1em; padding-left: 8px;">
    <strong>/Preprint/</strong><br>
    [Robust Fuzzy Multi-view Learning under View Conflict](https://siyuancncd.github.io/), Siyuan Duan, Yuan Sun, Dezhong Peng, Yingke Chen, Xi Peng, Peng Hu#, arXiv'2026.
  </li> -->

<!-- <ol class="bibliography"> -->
{% for link in site.data.publications.main %}

<li>
<div class="pub-row">
  <div class="col-sm-3 abbr" style="position: relative;padding-right: 10px;padding-left: 8px;">
    {% if link.image %} 
    <img src="{{ link.image }}" class="teaser img-fluid z-depth-1">
    <!-- <img src="{{ link.image }}" class="teaser img-fluid z-depth-1" style="width=100;height=30%"> -->
    <!-- {% if link.conference_short %}  -->
    <!-- <abbr class="badge">{{ link.conference_short }}</abbr> -->
    <!-- {% endif %} -->
    {% endif %}
  </div>
  <div class="col-sm-9" style="position: relative;padding-right: 12px;padding-left: 12px;">
      <!-- <div class="title"><a href="{{ link.link }}">{{ link.title }}</a></div> -->
<!--       <div class="title"><a></a> {{ link.title }} </div> -->
      <div class="title"><a href="{{ link.link }}" style="pointer-events: none; cursor: default;  color: #365486;"  tabindex="-1" aria-disabled="true" onclick="return false;">{{ link.title }}</a></div>
      <div class="author">{{ link.authors }}</div> 
      <div class="periodical"><em>{{ link.conference }}</em>
      </div>
    <div class="links">
      {% if link.link %} 
      <a href="{{ link.link }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Link</a>
      {% endif %}
      {% if link.code %} 
      <a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Code</a>
      {% endif %}
      {% if link.report %} 
      <a href="{{ link.report }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Report</a>
      {% endif %}
      {% if link.video %} 
      <a href="{{ link.video }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Video</a>
      {% endif %}
      {% if link.page %} 
      <a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Project Page</a>
      {% endif %}
      {% if link.bibtex %} 
      <a href="{{ link.bibtex }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">BibTex</a>
      {% endif %}
      {% if link.notes %} 
      <strong> <i style="color:#e74d3c">{{ link.notes }}</i></strong>
      {% endif %}
      {% if link.others %} 
      {{ link.others }}
      {% endif %}
    </div>
  </div>
</div>
</li>
<!-- <br> -->
<!-- {% if forloop.last == false %}<br>{% endif %} -->
{% endfor %}
</ol>

</div>



“*” and “#” indicate equal contribution and the corresponding author, respectively. For full publications, please refer to my [Google Scholar](https://scholar.google.com/citations?user=Zck_72MAAAAJ&hl=en).

