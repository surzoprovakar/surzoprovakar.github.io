<style>
.publications ol.bibliography li .abbr .publisher {
  position: absolute;
  top: 122px;
  left: 16px;
  transform: translateY(-100%);
  padding: 2px 8px;
  background: #cfe0f5;
  color: #002D72;
  border: 1px solid #8fb2dc;
  border-radius: 2px;
  font-size: 12px;
  font-weight: 600;
  line-height: 1.3;
}
.publications ol.bibliography li .links a.btn.btn-doi {
  background: #008080;
  color: #fff;
  border: 1px solid #008080;
  border-radius: 999px;
}
.publications ol.bibliography li .links a.btn.btn-doi:hover {
  background: #006666;
  border-color: #006666;
  color: #fff;
}
.publications ol.bibliography li .links .acm-badge {
  width: 30px;
  height: 30px;
  margin-left: 4px;
  vertical-align: middle;
}
</style>

<h2 id="publications" style="margin: 2px 0px -15px;">Publications</h2>

<div class="publications">
<ol class="bibliography">

{% for link in site.data.publications.main %}

<li>
<div class="pub-row">
  <div class="col-sm-3 abbr" style="position: relative;padding-right: 15px;padding-left: 15px;">
    {% if link.image %} 
    <img src="{{ link.image }}" class="teaser img-fluid z-depth-1" alt="">
    {% if link.conference_short %} 
    <abbr class="badge">{{ link.conference_short }}</abbr>
    {% endif %}
    {% if link.publisher %} 
    <span class="publisher">{{ link.publisher }}</span>
    {% endif %}
    {% endif %}
  </div>
  <div class="col-sm-9" style="position: relative;padding-right: 15px;padding-left: 20px;">
      <div class="title"><a href="{{ link.pdf }}" target="_blank">{{ link.title }}</a></div>
      <div class="author">{{ link.authors }}</div>
      <div class="periodical"><em>{{ link.conference }}</em>
      </div>
    <div class="links">
      {% if link.pdf %} 
      <a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">PDF</a>
      {% endif %}
      {% if link.code %} 
      <a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Code</a>
      {% endif %}
      {% if link.page %} 
      <a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Project Page</a>
      {% endif %}
      {% if link.bibtex %} 
      <a href="{{ link.bibtex }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">BibTex</a>
      {% endif %}
      {% if link.slides %} 
      <a href="{{ link.slides }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Slides</a>
      {% endif %}
      {% if link.doi %} 
      <a href="https://doi.org/{{ link.doi }}" class="btn btn-sm z-depth-0 btn-doi" role="button" target="_blank" style="font-size:12px;">DOI</a>
      {% endif %}
      {% if link.badges contains "available" %} 
      <img src="./assets/img/badges/artifacts_available_v1_1.png" class="acm-badge" alt="ACM Artifacts Available" title="ACM Artifacts Available">
      {% endif %}
      {% if link.badges contains "functional" %} 
      <img src="./assets/img/badges/artifacts_evaluated_functional_v1_1.png" class="acm-badge" alt="ACM Artifacts Evaluated: Functional" title="ACM Artifacts Evaluated: Functional">
      {% endif %}
      {% if link.notes %} 
      <strong>&nbsp;<i style="color:#008080; font-style: normal;">{{ link.notes }}</i></strong>
      {% endif %}
      {% if link.others %} 
      {{ link.others }}
      {% endif %}
    </div>
  </div>
</div>
</li>
<br>

{% endfor %}

</ol>
</div>