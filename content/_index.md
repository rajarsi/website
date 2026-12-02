---
# Home page. Layout: layouts/_partials/hbx/blocks/profile-home/block.html
# Name, role, affiliation and profile links come from data/authors/me.yaml.
# Featured papers are the publications marked `featured: true`.
title: ''
summary: ''
description: "Dr. Snigdha Sen, PhD guide at MIT Bengaluru (MAHE), Bangalore. Machine learning for astronomy, astroinformatics and explainable AI for space science."
seo:
  title: "Dr. Snigdha Sen | Machine Learning for Astronomy | PhD Guide, MIT Bengaluru"
date: 2026-10-30
type: landing

sections:
  - block: profile-home
    content:
      username: me
      eyebrow: Machine Learning for Astronomy · Deep Learning · Explainable AI
      role: Senior Assistant Professor, School of Computer Engineering
      statement: I apply deep learning and explainable AI to astronomical big data and space science — from estimating galaxy redshifts to making models trustworthy for satellite systems.
      statement_short: Deep learning and explainable AI for astronomical big data and space science.
      portrait: portrait.jpg
      buttons:
        - text: Download CV
          url: uploads/resume.pdf
          icon: download
        - text: Speaker Profile
          url: uploads/speaker-profile.pdf
          icon: mic
          style: outline
      stats:
        - value: '16'
          label: years of teaching
        - value: '46'
          label: Scopus-indexed publications
        - value: '4'
          label: doctoral scholars currently guiding
        - value: '2'
          label: patents
      about:
        title: Academician, researcher, mentor
        text: |-
          Dr. Snigdha Sen is a Senior Assistant Professor in the School of Computer Engineering at Manipal Institute of Technology Bengaluru (Bangalore), part of Manipal Academy of Higher Education (MAHE), with around 16 years of teaching experience. She is a PhD guide at MAHE and currently supervises four doctoral scholars. Before joining Manipal she was an Associate Professor at Global Academy of Technology, Bengaluru.

          Her research applies machine learning and deep learning to astronomy and space science. She holds a PhD from IIIT Allahabad, where her thesis was on deep learning for astronomical data, an M.Tech in Information Technology from Jadavpur University and a B.E. from UIT, University of Burdwan. She has published over 40 SCI- and Scopus-indexed papers and is a life member of the Computer Society of India.
      research:
        title: Four connected themes
        items:
          - title: Astroinformatics
            art: astro
            text: Deep learning for photometric redshift estimation, imbalanced astronomical data and galaxy-image clustering.
          - title: Explainable AI for space
            art: space
            text: Interpretable models for safety-critical settings such as satellite telemetry anomaly detection.
          - title: Computer vision
            art: vision
            text: CNN, U-Net and transformer models for image steganography, medical segmentation and video captioning.
          - title: Big data & applied AI
            art: data
            text: Scalable learning on Spark, and machine learning for healthcare, materials science and social good.
      featured:
        title: Featured papers
      highlights:
        title: Talks, grants, patents and editorial roles
        more_url: experience/
        cards:
          - title: Invited talks
            dark: true
            items:
              - Transformer models for astronomical data — **IUCAA, Pune**
              - AI/ML training programme — **ISRO ISTRAC**
              - Skewed data distributions — **IIIT Allahabad**
              - Deep Learning & its Application — **IIIT Lucknow**
          - title: Research grants
            items:
              - ML prediction of PCOD likelihood — **VGST, Co-PI**
              - Small language models as subject experts — **KSCST**
              - Care-In-A-Cup assistive technology — **KSCST**
          - title: Patents
            items:
              - Multimodal on-device emergency detection with indoor localization — **published**
              - Optimizing emergency medical response through real-time data integration — **published**
          - title: Editorial board
            items:
              - Editorial board member — **The Visual Computer**
              - Editorial board member — **Frontiers in Big Data**
      supervision:
        title: PhD supervision in machine learning for astronomy
        text: I am a PhD guide (research supervisor) at Manipal Academy of Higher Education, Bengaluru, currently supervising four doctoral scholars. I welcome PhD and M.Tech applicants who want to work in these areas.
        items:
          - title: Machine learning for astronomy
            text: Photometric redshift estimation, galaxy image clustering and imbalanced astronomical datasets.
          - title: Explainable AI for space systems
            text: Interpretable models for satellite telemetry and other safety-critical space applications.
          - title: Deep learning and big data
            text: Vision models, transformers and scalable learning on Spark for large scientific datasets.
        apply: See how to apply
      contact:
        title: Get in touch
        text: Prospective students and collaborators are welcome.
        email: snigdha.sen@manipal.edu
        hours: Meetings by appointment. Please email first.
        directions: https://www.google.com/maps/search/?api=1&query=Manipal+Institute+of+Technology+Bengaluru
        # DRAFT for Snigdha to review
        students:
          title: Prospective PhD and M.Tech students
          text: 'I welcome motivated students who want to work on deep learning for astronomical data, explainable AI or computer vision. To help me reply quickly:'
          items:
            - 'Email me with the subject line **"Prospective PhD student: your name"** (or M.Tech).'
            - Attach your CV and say, in one paragraph, which of my research themes interests you and why.
            - Mention your programming and machine-learning experience, with links to code or projects if you have them.
            - PhD admission at MAHE follows the university's admission cycle, so please also check MAHE's PhD admission notices for eligibility and dates.
        address:
          - School of Computer Engineering
          - Manipal Institute of Technology Bengaluru, MAHE
          - Bengaluru, Karnataka, India
    design:
      spacing:
        padding: ['0', '0', '0', '0']
---
