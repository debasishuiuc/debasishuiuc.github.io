---
layout: default
title: Home
---

<section class="hero" style="display: block; background: #f3e6d8;">
  <div style="max-width: 100%;">
    <div style="text-align: center;">
      <h1>Complex Fluids and Biological Systems at the Microscale</h1>
      <div class="subtitle">
        <a href="https://www.strath.ac.uk/research/subjects/mathematicsstatistics/appliedcomputationalmathematics/" target="_blank" rel="noopener noreferrer">Applied and Computational Mathematics Group</a>
      </div>
      <div class="affiliation">
        <a href="https://www.strath.ac.uk/science/mathematicsstatistics/" target="_blank" rel="noopener noreferrer">Department of Mathematics and Statistics</a><br>
        <a href="https://www.strath.ac.uk/" target="_blank" rel="noopener noreferrer">University of Strathclyde</a>
      </div>
    </div>

    <p>
      Our group works on problems in microscale fluid dynamics, active matter, electrohydrodynamics, and biological flows, with a particular emphasis on developing novel computational methods for complex fluids. Many of these problems are motivated by simple physical observations, laboratory experiments, and fundamental questions arising in soft matter and biological fluid mechanics.
    </p>

    <p>
      We combine expertise in applied and computational mathematics with backgrounds spanning engineering and physics, allowing us to approach these problems from both theoretical and practical perspectives.
    </p>

    <p>
      We are always interested in working with motivated students and postdoctoral researchers, and we welcome opportunities for collaboration with other research groups. Please feel free to get in touch if you would like to discuss potential projects or have any questions.
    </p>

    <div class="links">
      <a href="mailto:debasish.das@strath.ac.uk">✉️ Email</a>
      <a href="{{ '/files/debasishdas.pdf' | relative_url }}">📄 CV</a>
      <a href="https://www.strath.ac.uk/staff/dasdebasishdr/">🏛️ Strathclyde Profile</a>
      <a href="https://scholar.google.com/citations?user=48mN8SQAAAAJ&hl=en">🎓 Google Scholar</a>
      <a href="https://www.linkedin.com/in/debasishdas1/">💼 LinkedIn</a>
      <a href="https://x.com/drdebadas">𝕏 Twitter/X</a>
    </div>
  </div>
</section>

<section class="section-card" style="background: #f3e6d8;">
  <h2>News</h2>
  <ul class="news-list">
    <li><strong>28 Feb–5 Mar 2027</strong> – Debasish is scheduled to give the contributed talk “Learning Predictive Dynamics of Deformable Objects in Fluids” at <a href="https://wmw-aspen.github.io/">World Modeling for Physics</a> at the Aspen Center for Physics.</li>
    <li><strong>Nov 2026</strong> – Debasish attended the <a href="https://www.aps.org/events/2026/dfd-annual-meeting-2026">APS Division of Fluid Dynamics Annual Meeting</a> in Orlando and the <a href="https://www.aiche.org/conferences/aiche-annual-meeting/2026">AIChE Annual Meeting</a> in Minneapolis.</li>
    <li><strong>Oct 2026</strong> – Congratulations to Michael McDougall on graduating with his PhD. His <a href="https://doi.org/10.1103/lrkw-739x">paper on electrohydrodynamic interactions between drops</a> was published in <em>Physical Review Fluids</em> and selected as an Editors’ Suggestion.</li>
    <li><strong>Oct 2026</strong> – The Leverhulme-funded <a href="{{ '/research/' | relative_url }}#active-self-propelled-helices">Active Self-Propelled Helices</a> project began. <a href="{{ '/people/' | relative_url }}">Prabakaran Rajamanickam and Harmandeep Singh Sidhu</a> joined the group as a postdoctoral research associate and a PhD student, respectively.</li>
    <li><strong>Sept 2026:</strong> Debasish attended the <a href="https://www.we-heraeus-stiftung.de/veranstaltungen/nonlinear-dynamics-and-emergence-across-scales-active-chaotic-and-complex-systems/" target="_blank" rel="noopener noreferrer"><strong>Nonlinear Dynamics and Emergence Across Scales: Active, Chaotic, and Complex Systems</strong></a> conference in Roscoff, Brittany.</li>
<!--
    LEVERHULME NEWS TEMPLATE / ARCHIVE
    <li><strong>Mar 2026:</strong> The group received funding from the <a href="https://www.leverhulme.ac.uk/" target="_blank" rel="noopener noreferrer">Leverhulme Trust</a> for a fully-funded <strong>PhD</strong> and <strong>PDRA</strong> position. <strong>Both positions have now been filled.</strong> <a href="{{ '/openings/' | relative_url }}">Click here for project details.</a></li>
-->
    <li><strong>Jan 2026:</strong> Debasish gave a research talk in the Department of Chemical Engineering at Stanford.</li>
    <li><strong>Oct 2025</strong> – Debasish began teaching <a href="https://smstc.ac.uk/modules/asymptotic-and-analytical-methods">Asymptotic and Analytical Methods</a> through the Scottish Mathematical Sciences Training Centre (SMSTC). Interested students at Scottish universities can register via the <a href="https://smstc.ac.uk/" target="_blank" rel="noopener noreferrer">SMSTC website</a>.</li>
    <li><strong>Sept 2025</strong> – Debasish gave an invited talk at the <a href="https://www.mnf2025.eng.ed.ac.uk/home/">9th International Conference on Micro and Nano Flows</a> in Edinburgh.</li>
    <li><strong>Jul 2025:</strong> The work on cilia was highlighted in <a href="https://www.strath.ac.uk/whystrathclyde/news/2025/lungcilia/" target="_blank" rel="noopener noreferrer">Strathclyde News</a> and received press coverage in the national Indian newspaper <em>The Statesman</em>.</li>
    <li><strong>Jul 2025</strong> – Collaborative work with the Cicuta Lab at Cambridge on cilia dynamics was <a href="https://doi.org/10.1073/pnas.2419032122">published in PNAS</a>.</li>
  </ul>
</section>

<section class="section-card" style="background: #f3e6d8;">
  <div class="video-rotator">
    <div style="height: 430px; display: flex; align-items: center; justify-content: center; border-radius: 12px; overflow: hidden;">
      <video id="rotating-video" controls autoplay muted playsinline preload="metadata"
             style="width: 100%; height: 100%; object-fit: contain;">
        <source src="{{ '/videos/2025_PNAS_1.mp4' | relative_url }}" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </div>
    <div id="rotating-caption" class="video-caption" style="margin-top: 10px;">
      Flow above cilia
    </div>
  </div>
</section>

<script>
document.addEventListener("DOMContentLoaded", function () {
  const playlist = [
    {
      src: "{{ '/videos/2025_PNAS_1.mp4' | relative_url }}",
      caption: "Flow above cilia"
    },
    {
      src: "{{ '/videos/2024_PRR.mp4' | relative_url }}",
      caption: "Bacteria hovering"
    },
    {
      src: "{{ '/videos/2024_PRR_2_web.mp4' | relative_url }}",
      caption: "Ellipsoidal cell-body: top view"
    },
    {
      src: "{{ '/videos/2024_PRR_3_web.mp4' | relative_url }}",
      caption: "Ellipsoidal cell-body: side view"
    },
    {
      src: "{{ '/videos/2024_PRR_5_web.mp4' | relative_url }}",
      caption: "Spherical cell-body: top view"
    },
    {
      src: "{{ '/videos/2024_PRR_4_web.mp4' | relative_url }}",
      caption: "Spherical cell-body: side view"
    },
    {
      src: "{{ '/videos/2023_JFM_1.mp4' | relative_url }}",
      caption: "Quincke rotation"
    },
    {
      src: "{{ '/videos/2017_JFM_3_web.mp4' | relative_url }}",
      caption: "Taylor regime: weak electric fields"
    },
    {
      src: "{{ '/videos/2017_JFM_4_web.mp4' | relative_url }}",
      caption: "Quincke regime: strong electric fields"
    },
    {
      src: "{{ '/videos/2019_PRL_1_web.mp4' | relative_url }}",
      caption: "Chiral object translating due to Quincke rotation"
    },
    {
      src: "{{ '/videos/2019_PRL_2_web.mp4' | relative_url }}",
      caption: "Optimum swimming speed at intermediate thickness"
    }
  ];

  const video = document.getElementById("rotating-video");
  const caption = document.getElementById("rotating-caption");
  let current = Math.floor(Math.random() * playlist.length);

  function loadVideo(index) {
    video.src = playlist[index].src;
    caption.textContent = playlist[index].caption;
    video.load();
    video.play().catch(() => {});
  }

  video.addEventListener("ended", function () {
    current = (current + 1) % playlist.length;
    loadVideo(current);
  });

  loadVideo(current);
});
</script>
