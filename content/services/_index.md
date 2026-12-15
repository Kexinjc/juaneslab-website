---
title: Services
date: 2026-12-11
type: landing

sections:
  - block: markdown
    id: services-intro
    content:
      title: Services
      subtitle: Open for collaborations
      text: |
        <p class="jl-svc-lead">
          Besides our own research, we open our equipment and expertise to academic groups, hospitals and companies. We can help you design, run and analyse your experiments, from the first idea to the final data.
        </p>

        <nav class="jl-svc-overview" aria-label="Services overview">
        <a href="#live-imaging"><span class="jl-svc-num">01</span><strong>Live-cell imaging</strong><span>Migration, forces and cell behaviour over time</span></a>
        <a href="#fixed-imaging"><span class="jl-svc-num">02</span><strong>Fixed-cell imaging</strong><span>Immunofluorescence and marker quantification</span></a>
        <a href="#ai-analysis"><span class="jl-svc-num">03</span><strong>AI image analysis</strong><span>Automated segmentation, tracking and morphology</span></a>
        <a href="#respirometry"><span class="jl-svc-num">04</span><strong>Respirometry</strong><span>Mitochondrial function and cell metabolism</span></a>
        </nav>
    design:
      columns: '1'
      spacing:
        padding: ['56px', '0', '8px', '0']

  - block: markdown
    id: services-list
    content:
      title:
      text: |
        <section class="jl-svc" id="live-imaging">
        <div class="jl-svc-copy">
        <span class="jl-svc-num">01</span>
        <h2>Live-cell imaging and cell dynamics</h2>
        <ul class="jl-svc-tags"><li>Leica DMi8</li><li>Up to 4 colours</li><li>Multipoint time-lapse</li></ul>
        <p class="jl-svc-intro">We film living cells over hours or days to see how they move, interact and generate forces.</p>
        <ul class="jl-svc-assays">
        <li><strong>Wound healing</strong><span>Collective cell migration and gap closure.</span></li>
        <li><strong>Co-culture</strong><span>How different cell types influence each other.</span></li>
        <li><strong>Traction force microscopy</strong><span>The forces cells exert on their substrate.</span></li>
        <li><strong>Cell tracking</strong><span>Single cells or cells moving collectively: trajectories, velocity, accumulated and Euclidean distance.</span></li>
        <li><strong>3D spheroid invasion</strong><span>How cells escape the spheroid core and invade the surrounding matrix.</span></li>
        </ul>
        </div>
        <div class="jl-svc-media jl-svc-media--pair">
        <figure>
        <video autoplay muted loop playsinline preload="metadata" poster="{{< relurl "/media/services-wound-healing-poster.jpg" >}}" aria-label="Time-lapse of a wound healing assay in which cells migrate to close the gap"><source src="{{< relurl "/media/services-wound-healing.mp4" >}}" type="video/mp4" /></video>
        <figcaption>Wound healing</figcaption>
        </figure>
        <figure>
        <video autoplay muted loop playsinline preload="metadata" poster="{{< relurl "/media/services-focal-adhesions-poster.jpg" >}}" aria-label="Time-lapse of a migrating cell with fluorescently labelled focal adhesions"><source src="{{< relurl "/media/services-focal-adhesions.mp4" >}}" type="video/mp4" /></video>
        <figcaption>A migrating cell, live</figcaption>
        </figure>
        </div>
        </section>

        <section class="jl-svc jl-svc--reverse" id="fixed-imaging">
        <div class="jl-svc-copy">
        <span class="jl-svc-num">02</span>
        <h2>Fixed-cell imaging</h2>
        <ul class="jl-svc-tags"><li>Immunofluorescence</li><li>Leica DMi8</li><li>Multipoint</li></ul>
        <p class="jl-svc-intro">We stain and image fixed samples to see their <strong>spatial</strong> and <strong>temporal</strong> location and their levels, across many different cell backgrounds.</p>
        <ul class="jl-svc-assays">
        <li><strong>Immunofluorescence</strong><span>Staining and imaging of proteins and cell structures.</span></li>
        <li><strong>Marker quantification</strong><span>Protein levels per cell and number of positive cells.</span></li>
        <li><strong>Multipoint imaging</strong><span>Many wells, plates and conditions in one run.</span></li>
        </ul>
        </div>
        <div class="jl-svc-media jl-svc-circles">
        <figure><img src="{{< relurl "/media/services-imaging-cultures.png" >}}" alt="Fluorescence image of a dense cell culture" loading="lazy" /><figcaption>Fluorescent cell culture</figcaption></figure>
        <figure><img src="{{< relurl "/media/services-imaging-cells.png" >}}" alt="Immunostained cancer cells with nuclei in yellow and the cytoskeleton in magenta and cyan" loading="lazy" /><figcaption>Immunostained cancer cells</figcaption></figure>
        <figure><img src="{{< relurl "/media/services-imaging-tfm.png" >}}" alt="Traction force map showing the forces a cell cluster exerts on its substrate" loading="lazy" /><figcaption>Traction force map</figcaption></figure>
        <figure><img src="{{< relurl "/media/services-imaging-spheroid.png" >}}" alt="Brightfield image of a 3D cell spheroid" loading="lazy" /><figcaption>3D cell spheroid</figcaption></figure>
        </div>
        </section>

        <section class="jl-svc" id="ai-analysis">
        <div class="jl-svc-copy">
        <span class="jl-svc-num">03</span>
        <h2>AI-based image analysis</h2>
        <ul class="jl-svc-tags"><li>Computer vision</li><li>Cell tracking</li><li>Morphology</li></ul>
        <p class="jl-svc-intro">We turn microscopy images and videos into numbers with artificial intelligence, making the analysis faster, more objective and reproducible.</p>
        <ul class="jl-svc-assays">
        <li><strong>Segmentation and tracking</strong><span>Every cell detected and followed automatically.</span></li>
        <li><strong>Morphology</strong><span>Shape features from thousands of cells.</span></li>
        <li><strong>Migration and invasion profiling</strong><span>Aiming to predict the metastatic potential of cancer cells.</span></li>
        </ul>
        </div>
        <div class="jl-svc-media">
        <figure>
        <img class="jl-svc-img-round" src="{{< relurl "/media/services-ai-segmentation.jpg" >}}" alt="Automated segmentation of a cell monolayer, with each cell outlined in a different colour" loading="lazy" />
        <figcaption>Automated cell segmentation</figcaption>
        </figure>
        </div>
        </section>

        <section class="jl-svc jl-svc--reverse" id="respirometry">
        <div class="jl-svc-copy">
        <span class="jl-svc-num">04</span>
        <h2>High-resolution respirometry</h2>
        <ul class="jl-svc-tags"><li>Oroboros oxygraph</li><li>PreSens SDR</li><li>2D and 3D models</li></ul>
        <p class="jl-svc-intro">We measure in real time how much oxygen cells consume in adherent conditions, a direct readout of how well their mitochondria produce energy.</p>
        <ul class="jl-svc-assays">
        <li><strong>Mitochondrial respiration</strong><span>Oxidative phosphorylation (OXPHOS) with high-resolution oxygraphy.</span></li>
        <li><strong>Mitochondrial stress test</strong><span>Basal and maximal respiration, ATP production, proton leak and spare capacity.</span></li>
        <li><strong>Multi-well oxygen and pH monitoring</strong><span>Up to 24 wells at once, non-invasively and inside the incubator, with the PreSens SensorDish® Reader.</span></li>
        <li><strong>Metabolic readouts</strong><span>Oxygen consumption rate, acidification as a readout of glycolytic activity, reactive oxygen species (ROS) and more.</span></li>
        </ul>
        </div>
        <div class="jl-svc-media jl-svc-media--pair jl-svc-media--resp">
        <figure class="jl-svc-fig-wide">
        <img class="jl-svc-img-blend" src="{{< relurl "/media/services-respirometry.jpg" >}}" alt="Oroboros high-resolution oxygraph in the lab, a mitochondrial stress test profile and fluorescently labelled mitochondria in cells" loading="lazy" />
        <figcaption>Oroboros oxygraph</figcaption>
        </figure>
        <figure class="jl-svc-fig-narrow">
        <img class="jl-svc-img-round" src="{{< relurl "/media/services-sdr.jpg" >}}" alt="SensorDish Reader plates inside a cell culture incubator, with live oxygen curves on a laptop" loading="lazy" />
        <figcaption>PreSens SensorDish® Reader<br />Image: PreSens</figcaption>
        </figure>
        </div>
        </section>
    design:
      columns: '1'
      spacing:
        padding: ['8px', '0', '16px', '0']

  - block: markdown
    id: services-how
    content:
      title:
      text: |
        <div class="jl-svc-steps">
        <h2>How it works</h2>
        <ol>
        <li><span class="jl-svc-step">1</span><strong>Tell us about your project</strong><span>Send us a short description of your question and samples.</span></li>
        <li><span class="jl-svc-step">2</span><strong>We plan it together</strong><span>We choose the best assays and design the experiment with you.</span></li>
        <li><span class="jl-svc-step">3</span><strong>We run and analyse</strong><span>You receive the images and/or the quantified data, together with our interpretation.</span></li>
        </ol>
        </div>

        <div class="jl-service-cta">
        <h3>Interested in working with us?</h3>
        <p>Tell us about your project and we will get back to you to discuss how we can help.</p>
        <a class="jl-btn jl-btn-primary" href="mailto:majuanes@cipf.es">Email us</a>
        <a class="jl-btn jl-btn-ghost" href="{{< relurl "/contact/" >}}">Contact page</a>
        </div>
    design:
      columns: '1'
      spacing:
        padding: ['16px', '0', '64px', '0']
---
