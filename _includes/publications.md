<h2 id="publications" style="margin: 2px 0px -15px;">Selected Research</h2>

<div class="publications">
  <div class="research-tools">
    <div><span><sup>*</sup> Equal contribution,</span> <span><sup>†</sup> Corresponding author,</span> <span><sup>^</sup> Research mentees</span></div>
    <a class="scholar" href="https://scholar.google.com/citations?user=mrfO62wAAAAJ">Full list on Google Scholar ↗</a>
  </div>

  {% for area in site.data.publications.areas %}
  <h3 id="{{ area.name | slugify }}">{{ area.name }} <span>{{ area.description | escape }}</span></h3>
  <ol class="bibliography" aria-labelledby="{{ area.name | slugify }}">
    {% for link in area.papers %}
    <li{% if link.image %} class="with-teaser"{% endif %}>
      {% if link.image %}
      <button type="button" class="teaser-trigger" aria-haspopup="dialog" aria-label="Enlarge figure for {{ link.title | escape }}">
        <img src="{{ link.image }}" class="teaser img-fluid z-depth-1" alt="Overview of {{ link.title | escape }}" loading="lazy">
      </button>
      {% endif %}
      <div>
        <div class="title"><a href="{{ link.pdf }}">
          {%- if link.image -%}
            {%- assign words = link.title | split: " " -%}
            {%- assign prefix_length = words.size | minus: 2 -%}
            {{ words | slice: 0, prefix_length | join: " " | escape }} <span>{{ words | slice: -2, 2 | join: " " | escape }}</span>
          {%- else -%}
            {{ link.title | escape }}
          {%- endif -%}
        </a></div>
        <details class="research-qa">
          <summary>{{ link.question | escape }}</summary>
          <p>{{ link.contribution | escape }}</p>
        </details>
        <div class="author">
          {% assign authors = link.authors | split: ", " %}
          {% for author in authors -%}
            <span>{{ author }}{% unless forloop.last %},{% endunless %}</span>
            {%- if forloop.rindex == 2 %}&nbsp;{% elsif forloop.last == false %} {% endif -%}
          {%- endfor %}
        </div>
        <div class="publication-meta">
          <div class="periodical">{{ link.conference }}</div>
          {% if link.notes %}
          <strong style="color:#e74d3c; font-size:14px;">{{ link.notes }}</strong>
          {% endif %}
          <div class="links">
            {% if link.pdf %}
            <a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">PDF</a>
            {% endif %}
            {% if link.code %}
            <a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Code</a>
            {% endif %}
            {% if link.data %}
            <a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Data</a>
            {% endif %}
            {% if link.page %}
            <a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Project Page</a>
            {% endif %}
          </div>
        </div>
      </div>
    </li>
    {% endfor %}
  </ol>
  {% endfor %}

  <dialog class="teaser-viewer" aria-label="Paper figure">
    <form method="dialog"><button type="submit">Close ×</button></form>
    <img alt="">
  </dialog>
</div>

<script>
(() => {
  const viewer = document.querySelector('.publications .teaser-viewer');
  const figure = viewer.querySelector('img');
  document.querySelectorAll('.publications .teaser-trigger').forEach(trigger => {
    trigger.addEventListener('click', () => {
      const thumbnail = trigger.querySelector('img');
      figure.src = thumbnail.src;
      figure.alt = thumbnail.alt;
      viewer.showModal();
    });
  });
  viewer.addEventListener('click', event => {
    if (event.target === viewer) viewer.close();
  });
})();
</script>
