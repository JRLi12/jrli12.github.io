
<h2 id="publications">Publications</h2>

<div class="publications">

{% for area in site.data.publications.areas %}

  {% assign area_pubs = site.data.publications.main | where: "area", area.key %}

  {% if area_pubs.size > 0 %}

  <div class="research-area">

    <h3 class="research-area-title">{{ area.title }}</h3>

    <ol class="bibliography">

      {% for link in area_pubs %}

      {% assign image_path = link.image | default: "" | strip %}
      {% assign image_fit = link.image_fit | default: "" | strip %}
      {% assign image_position = link.image_position | default: "" | strip %}
      {% assign pdf_url = link.pdf | default: "" | strip %}
      {% assign arxiv_url = link.arxiv | default: "" | strip %}
      {% assign code_url = link.code | default: "" | strip %}
      {% assign page_url = link.page | default: "" | strip %}
      {% assign conference_short = link.conference_short | default: "" | strip %}
      {% assign conference = link.conference | default: "" | strip %}
      {% assign authors = link.authors | default: "" | strip %}
      {% assign notes = link.notes | default: "" | strip %}
      {% assign others = link.others | default: "" | strip %}

      {% assign review_status = notes | downcase %}
      {% assign is_under_review = false %}

      {% if review_status == "under review" %}
        {% assign is_under_review = true %}
      {% endif %}

      <li>

        <div class="pub-row{% if image_path != '' %} has-image{% else %} no-image{% endif %}">

          {% if image_path != '' %}

          <div class="pub-teaser-wrap">

            <img src="{{ image_path }}"
                 class="teaser img-fluid z-depth-1"
                 alt="{{ link.title | escape }}"
                 {% if image_fit != '' or image_position != '' %}
                 style="{% if image_fit != '' %}object-fit: {{ image_fit }} !important;{% endif %}{% if image_position != '' %} object-position: {{ image_position }};{% endif %}"
                 {% endif %}>

            {% unless is_under_review %}

              {% if conference_short != '' %}
              <abbr class="badge">{{ conference_short }}</abbr>
              {% endif %}

            {% endunless %}

          </div>

          {% endif %}

          <div class="pub-content">

            <div class="title">

              {% if is_under_review %}

                {{ link.title }}

              {% elsif page_url != '' %}

                <a href="{{ page_url }}"
                   target="_blank"
                   rel="noopener">{{ link.title }}</a>

              {% elsif pdf_url != '' %}

                <a href="{{ pdf_url }}"
                   target="_blank"
                   rel="noopener">{{ link.title }}</a>

              {% elsif arxiv_url != '' %}

                <a href="{{ arxiv_url }}"
                   target="_blank"
                   rel="noopener">{{ link.title }}</a>

              {% else %}

                {{ link.title }}

              {% endif %}

            </div>

            {% if authors != '' %}

            <div class="author">
              {{ authors }}
            </div>

            {% endif %}

            {% unless is_under_review %}

              {% if conference != '' %}

              <div class="periodical">
                <em>{{ conference }}</em>
              </div>

              {% endif %}

            {% endunless %}

            {% if is_under_review %}

            <div class="links">
              <strong>
                <i class="pub-note">Under Review</i>
              </strong>
            </div>

            {% else %}

              {% if pdf_url != '' or arxiv_url != '' or code_url != '' or page_url != '' or notes != '' %}

              <div class="links">

                {% if pdf_url != '' %}

                <a href="{{ pdf_url }}"
                   class="btn btn-sm z-depth-0"
                   target="_blank"
                   rel="noopener">PDF</a>

                {% endif %}

                {% if arxiv_url != '' %}

                <a href="{{ arxiv_url }}"
                   class="btn btn-sm z-depth-0"
                   target="_blank"
                   rel="noopener">arXiv</a>

                {% endif %}

                {% if code_url != '' %}

                <a href="{{ code_url }}"
                   class="btn btn-sm z-depth-0"
                   target="_blank"
                   rel="noopener">Code</a>

                {% endif %}

                {% if page_url != '' %}

                <a href="{{ page_url }}"
                   class="btn btn-sm z-depth-0"
                   target="_blank"
                   rel="noopener">Page</a>

                {% endif %}

                {% if notes != '' %}

                <strong>
                  <i class="pub-note">{{ notes }}</i>
                </strong>

                {% endif %}

              </div>

              {% endif %}

            {% endif %}

            {% if others != '' %}

            <div class="pub-others">
              {{ others }}
            </div>

            {% endif %}

          </div>

        </div>

      </li>

      {% endfor %}

    </ol>

  </div>

  {% endif %}

{% endfor %}

</div>
