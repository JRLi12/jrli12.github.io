
<h2 id="publications">Publications</h2>

<div class="publications">

{% for area in site.data.publications.areas %}

  {% assign area_pubs = site.data.publications.main | where: "area", area.key %}

  {% if area_pubs.size > 0 %}

  <section class="research-area">

    <h3 class="research-area-title">{{ area.title }}</h3>

    <ol class="bibliography">

      {% for link in area_pubs %}

      {% assign image_path = link.image | default: "" | strip %}

      <li>

        <div class="pub-row{% if image_path != '' %} has-image{% else %} no-image{% endif %}">

          {% if image_path != '' %}

          <div class="pub-teaser-wrap">

            <img src="{{ image_path }}"
                 class="teaser img-fluid z-depth-1"
                 alt="{{ link.title }}"
                 {% if link.image_fit != blank or link.image_position != blank %}
                 style="{% if link.image_fit != blank %}object-fit: {{ link.image_fit }} !important;{% endif %}{% if link.image_position != blank %} object-position: {{ link.image_position }};{% endif %}"
                 {% endif %}>

            {% if link.conference_short != blank %}
            <abbr class="badge">{{ link.conference_short }}</abbr>
            {% endif %}

          </div>

          {% endif %}

          <div class="pub-content">

            <div class="title">
              {% if link.page != blank %}
                <a href="{{ link.page }}" target="_blank" rel="noopener">{{ link.title }}</a>
              {% elsif link.pdf != blank %}
                <a href="{{ link.pdf }}" target="_blank" rel="noopener">{{ link.title }}</a>
              {% else %}
                {{ link.title }}
              {% endif %}
            </div>

            {% if link.authors != blank %}
            <div class="author">{{ link.authors }}</div>
            {% endif %}

            {% if link.conference != blank %}
            <div class="periodical">
              <em>{{ link.conference }}</em>
            </div>
            {% endif %}

            <div class="links">

              {% if link.pdf != blank %}
              <a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" target="_blank" rel="noopener">PDF</a>
              {% endif %}

              {% if link.arxiv != blank %}
              <a href="{{ link.arxiv }}" class="btn btn-sm z-depth-0" target="_blank" rel="noopener">arXiv</a>
              {% endif %}

              {% if link.code != blank %}
              <a href="{{ link.code }}" class="btn btn-sm z-depth-0" target="_blank" rel="noopener">Code</a>
              {% endif %}

              {% if link.page != blank %}
              <a href="{{ link.page }}" class="btn btn-sm z-depth-0" target="_blank" rel="noopener">Page</a>
              {% endif %}

              {% if link.notes != blank %}
              <strong><i class="pub-note">{{ link.notes }}</i></strong>
              {% endif %}

            </div>

            {% if link.others != blank %}
            <div class="pub-others">{{ link.others }}</div>
            {% endif %}

          </div>

        </div>

      </li>

      {% endfor %}

    </ol>

  </section>

  {% endif %}

{% endfor %}

</div>
