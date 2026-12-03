---
layout: default
title: People
permalink: /people/
---

<div class="content-page">
  <h1 class="page-heading">People</h1>

  <div style="background: #f3e6d8; border-radius: 16px; padding: 24px; margin-bottom: 28px;">
    <div style="display: flex; flex-wrap: wrap; gap: 24px; align-items: flex-start;">
      <div style="flex: 1 1 520px; min-width: 260px;">
        <h2 style="margin-top: 0;">Debasish Das</h2>
        <p><strong>Lecturer in Applied Mathematics</strong><br>
        Department of Mathematics and Statistics<br>
        University of Strathclyde</p>

        <p>
          Debasish is a Lecturer in Applied Mathematics in the Department of Mathematics and Statistics at the University of
          Strathclyde. He completed a PhD in Mechanical Engineering at the University of California San Diego in 2016,
          and subsequently held postdoctoral positions in the Department of Applied Mathematics and Theoretical Physics (DAMTP)
          at the University of Cambridge. Before moving to UC San Diego,
          he studied at the University of Illinois Urbana–Champaign, where he completed an MS in Mechanical Science and
          Engineering with specialisation in Computational Science and Engineering. 
          He holds a B.Tech. in Mechanical Engineering from the National Institute of Technology, Rourkela.
        </p>
      </div>

      <div style="flex: 0 0 200px; text-align: right;">
        <img src="{{ '/images/deba_profile.jpeg' | relative_url }}" alt="Portrait of Debasish Das"
             style="width: 200px; max-width: 100%; border-radius: 16px; display: block; margin-left: auto;">
      </div>
    </div>
  </div>

  <div style="background: #f3e6d8; border-radius: 16px; padding: 24px; margin-bottom: 28px;">
    <div style="display: flex; flex-wrap: wrap; gap: 24px; align-items: flex-start;">
      <div style="flex: 1 1 520px; min-width: 260px;">
        <h2 style="margin-top: 0;">Prabakaran Rajamanickam</h2>
        <p><strong>Postdoctoral Research Associate</strong><br>
        University of Strathclyde<br>
        Since October 2026</p>

        <p>
          Prabakaran (Praba) studies suspensions of helical particles in electric fields as part of the Leverhulme-funded Active Self-Propelled Helices project. Praba holds a PhD from UC San Diego in Mechanical and Aerospace Engineering.
        </p>
      </div>

      {% assign prabakaran_photo = site.static_files | where: 'path', '/images/praba.jpg' | first %}
      {% if prabakaran_photo %}
      <div style="flex: 0 0 200px; text-align: right;">
        <img src="{{ prabakaran_photo.path | relative_url }}" alt="Portrait of Prabakaran Rajamanickam"
             style="width: 200px; max-width: 100%; border-radius: 16px; display: block; margin-left: auto;">
      </div>
      {% endif %}
    </div>
  </div>
  
  
   <div style="background: #f3e6d8; border-radius: 16px; padding: 24px; margin-bottom: 28px;">
    <div style="display: flex; flex-wrap: wrap; gap: 24px; align-items: flex-start;">
      <div style="flex: 1 1 520px; min-width: 260px;">
        <h2 style="margin-top: 0;">Harmandeep Singh Sidhu</h2>
        <p><strong>PhD Student</strong><br>
        University of Strathclyde<br>
        Since October 2026</p>

        <p>
          Harmandeep (Harry) develops slender-body theories for the electrohydrodynamics of particles as part of the Leverhulme-funded Active Self-Propelled Helices project. He earned a first-class bachelor’s degree in physics from the University of Dundee.
        </p>
      </div>

      {% assign harmandeep_photo = site.static_files | where: 'path', '/images/harmandeep.jpeg' | first %}
      {% if harmandeep_photo %}
      <div style="flex: 0 0 200px; text-align: right;">
        <img src="{{ harmandeep_photo.path | relative_url }}" alt="Portrait of Harmandeep Singh Sidhu"
             style="width: 200px; max-width: 100%; border-radius: 16px; display: block; margin-left: auto;">
      </div>
      {% endif %}
    </div>
  </div>

  <div style="background: #f3e6d8; border-radius: 16px; padding: 24px; margin-bottom: 28px;">
    <div style="display: flex; flex-wrap: wrap; gap: 24px; align-items: flex-start;">
      <div style="flex: 1 1 520px; min-width: 260px;">
        <h2 style="margin-top: 0;">Lauren Schofield</h2>
        <p><strong>PhD Student</strong><br>
        University of Strathclyde<br>
        Since 2022</p>

        <p>
          Lauren is a PhD student in the Department of Mathematics and Statistics at the University of
          Strathclyde. She joined the group in 2022. She holds a first class bachelor's degree in Mathematics from University of Strathclyde. Her doctoral work focuses on numerical methods for evaporating
          drops on inclined surfaces.
        </p>
      </div>

      <div style="flex: 0 0 200px; text-align: right;">
        <img src="{{ '/images/lauren.jpg' | relative_url }}" alt="Photo of Lauren Schofield"
             style="width: 200px; max-width: 100%; border-radius: 16px; display: block; margin-left: auto;">
      </div>
    </div>
  </div>

  <h2>Alumni</h2>
  <div style="background: #f3e6d8; border-radius: 16px; padding: 24px;">
    <div style="display: flex; flex-wrap: wrap; gap: 24px; align-items: flex-start;">
      <div style="flex: 1 1 520px; min-width: 260px;">
        <h3>Michael McDougall</h3>
        <p><strong>PhD, 2026</strong><br>
        University of Strathclyde</p>

        <p>
          Michael holds a first class bachelor’s degree in Mechanical Engineering from the University of Strathclyde. His doctoral research on the electrohydrodynamic interactions of drops included the effects of surfactants. He graduated in October 2026 and joined <a href="https://uk.leonardo.com/en/about/uk-locations/edinburgh">Leonardo in Edinburgh</a> as a systems engineer.
        </p>
      </div>

      <div style="flex: 0 0 200px; text-align: right;">
        <img src="{{ '/images/michael.jpg' | relative_url }}" alt="Portrait of Michael McDougall"
             style="width: 200px; max-width: 100%; border-radius: 16px; display: block; margin-left: auto;">
      </div>
    </div>
  </div>
</div>
