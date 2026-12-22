---
title: Home
date: 2023-10-24
type: landing
sections:
  - block: biography
    id: home
    design:
      show_status: false
      spacing:
        padding:
        - 1rem
        - '0'
        - 1rem
        - '0'
      biography:
        style: 'font-size: 1rem; line-height: 1.7;'
      avatar:
        size: medium
        shape: rounded
    content:
      username: me
  - block: markdown
    id: research
    design:
      columns: '1'
    content:
      title: Research
      text: |-
        My work asks how we can learn useful representations of long scientific and technical documents from their own structure, with less dependence on external labels.

        <div class="research-grid">
        <div class="research-card"><span class="research-label">01 / Learning from structure</span><h3>Self-supervised document representations</h3><p>Contrastive and predictive learning from sections within a document, including patent embeddings and SciJEPA for scientific papers.</p></div>
        <div class="research-card"><span class="research-label">02 / Finding technical evidence</span><h3>Dense and sparse retrieval</h3><p>Patent prior-art search, semantic coverage of long documents, and evaluation across abstracts, claims, and descriptions.</p></div>
        <div class="research-card"><span class="research-label">03 / Understanding model behaviour</span><h3>Representation geometry & evaluation</h3><p>How alignment and regularization affect retrieval, and how to evaluate errors in generated patent text.</p></div>
        </div>
  - block: markdown
    id: news
    design:
      columns: '1'
    content:
      title: News
      text: |-
        - **December 2026:** [Sophia-Bench](https://huggingface.co/datasets/Questel-AI-lab/sophia-bench) accepted to **ECIR 2027 (Resource Papers Track)**.
        - **August 2026:** Released [SciJEPA](https://arxiv.org/abs/2608.28625), on asymmetric within-document predictive learning for scientific document representation.
        - **July 2026:** Presented [Patent Representation Learning via Self-supervision](https://arxiv.org/abs/2511.10657) at **ICTIR 2026** in Melbourne.
        - **June 2026:** Presented [Sparse Coverage](https://arxiv.org/abs/2608.16918) at **CORIA 2026** in Nantes.
        - **February 2026:** Released a new preprint on citation-driven multi-view training for patent embeddings.
        - **June 2024:** Published [PatentEval](https://aclanthology.org/2024.naacl-long.147/) at **NAACL 2024**.
  - block: markdown
    id: publications
    design:
      columns: '1'
    content:
      title: Publications
      text: |-
        - Younes Djemmal, **You Zuo**, Kim Gerdes, and Kirian Guiller. [Sophia-Bench: A Multi-View, Multi-Jurisdiction Benchmark for Patent Retrieval](publication/sophia-bench/). **ECIR 2027 (Resource Papers Track, accepted)**. <span class="pub-badge pub-badge-conference">Conference</span> <span class="pub-links">[Dataset (Hugging Face)](https://huggingface.co/datasets/Questel-AI-lab/sophia-bench)</span>

        - **You Zuo**, Kim Gerdes, Éric de la Clergerie, and Benoît Sagot. [Patent Representation Learning via Self-supervision](https://arxiv.org/abs/2511.10657). **ICTIR 2026**. <span class="pub-badge pub-badge-conference">Conference</span> <span class="pub-links">[Paper](https://arxiv.org/abs/2511.10657) [DOI](https://doi.org/10.1145/3805713.3820439) [Code](https://github.com/ZoeYou/patentmapv0)</span>

        - **You Zuo**, Kim Gerdes, Éric de la Clergerie, and Benoît Sagot. [Sparse Coverage: Semantic Center Representations for Patent Prior-Art Retrieval](https://arxiv.org/abs/2608.16918). **CORIA 2026**. <span class="pub-badge pub-badge-conference">Conference</span> <span class="pub-links">[Paper](https://arxiv.org/abs/2608.16918) [HAL](https://hal.science/hal-05707237) [Code](https://github.com/ZoeYou/patent-sparse-coverage)</span>

        - **You Zuo**, Éric de la Clergerie, and Benoît Sagot. [Asymmetric Within-Document Predictive Learning for Scientific Document Representation](https://arxiv.org/abs/2608.28625). **ARTS @ TALN 2026**; arXiv version, 2026. <span class="pub-badge pub-badge-workshop">Workshop</span> <span class="pub-links">[Paper](https://arxiv.org/abs/2608.28625) [HAL](https://hal.science/hal-05707234)</span>

        - Younes Djemmal, **You Zuo**, Kim Gerdes, and Kirian Guiller. [Citation-Driven Multi-View Training for Patent Embeddings: QaECTER and Sophia-Bench](https://www.lisn.upsaclay.fr/publications/citation-driven-multi-view-training-for-patent-embeddings-qaecter-and-sophia-bench/). *Preprint*, 2026. <span class="pub-badge pub-badge-preprint">Preprint</span> <span class="pub-links">[HAL](https://www.lisn.upsaclay.fr/publications/citation-driven-multi-view-training-for-patent-embeddings-qaecter-and-sophia-bench/) [PDF](publication/qaecter-sophia-bench/paper.pdf)</span>

        - **You Zuo**, Kim Gerdes, Éric de la Clergerie, and Benoît Sagot. [PatentEval: Understanding Errors in Patent Generation](https://aclanthology.org/2024.naacl-long.147/). In *Proceedings of the 2024 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (NAACL 2024)*. <span class="pub-badge pub-badge-conference">Conference</span> <span class="pub-links">[ACL](https://aclanthology.org/2024.naacl-long.147/) [PDF](publication/patenteval/paper.pdf) [Code](https://github.com/ZoeYou/PatentEval)</span>

        - **You Zuo**, Benoît Sagot, Kim Gerdes, Houda Mouzoun, and Samir Ghamri Doudane. [Exploring Data-Centric Strategies for French Patent Classification: A Baseline and Comparisons](https://aclanthology.org/2023.jeptalnrecital-long.20/). In *Actes de la 30e Conférence sur le Traitement Automatique des Langues Naturelles (TALN 2023)*. <span class="pub-badge pub-badge-conference">Conference</span> <span class="pub-links">[ACL](https://aclanthology.org/2023.jeptalnrecital-long.20/) [PDF](publication/french-patent-classification-data-centric/paper.pdf) [Code](https://github.com/ZoeYou/Patent-Classification-2022)</span>

        - **You Zuo**, Houda Mouzoun, Samir Ghamri Doudane, Kim Gerdes, and Benoît Sagot. [Patent Classification using Extreme Multi-label Learning: A Case Study of French Patents](https://www.lisn.upsaclay.fr/publications/patent-classification-using-extreme-multi-label-learning-a-case-study-of-french-patents/). In *PatentSemTech 2022 Workshop, co-located with the 45th International ACM SIGIR Conference on Research and Development in Information Retrieval (SIGIR 2022)*. <span class="pub-badge pub-badge-workshop">Workshop</span> <span class="pub-links">[HAL](https://www.lisn.upsaclay.fr/publications/patent-classification-using-extreme-multi-label-learning-a-case-study-of-french-patents/) [PDF](publication/patent-classification-extreme-multi-label/paper.pdf)</span>

        - **You Zuo**, Yixuan Li, Alma Parias Garcia, and Kim Gerdes. [Technological Taxonomies for Hypernym and Hyponym Retrieval in Patent Texts](https://www.lisn.upsaclay.fr/publications/technological-taxonomies-for-hypernym-and-hyponym-retrieval-in-patent-texts/). In *Terminology & Ontology: Theories and Applications (ToTh 2022)*. <span class="pub-badge pub-badge-conference">Conference</span> <span class="pub-links">[HAL](https://www.lisn.upsaclay.fr/publications/technological-taxonomies-for-hypernym-and-hyponym-retrieval-in-patent-texts/) [PDF](publication/technological-taxonomies-patent-texts/paper.pdf) [Code](https://github.com/ZoeYou/AutoTaxo)</span>
  - block: markdown
    id: research-experience
    design:
      columns: '1'
    content:
      title: Research Experience
      text: |-
        - **AI Research Engineer**, Questel, Paris, France, Dec. 2022–present<br>
          Research and development in document and image retrieval, including representation models and evaluation, as well as agentic AI. Joined Qatent, which is now part of Questel.

        - **PhD Student — Industrial doctoral contract**, Inria Paris / Sorbonne Université / Qatent, Paris, France, 2023–Oct. 2026<br>
          Developed contrastive and predictive learning methods for scientific and technical documents, analysed embedding geometry and retrieval generalisation, and developed expert-informed evaluation of patent generation.

        - **Research Engineer**, Inria Paris, Oct. 2021-Nov. 2022<br>
          Worked on fine-grained patent classification in collaboration with [**INPI (French Intellectual Property Office)**](https://www.inpi.fr/), under the supervision of [Kim Gerdes](https://gerdes.fr/), [Benoît Sagot](https://pauillac.inria.fr/~sagot/), and Samir Ghamri Doudane.

        - **Research Internship**, LISN, Mar. 2021-Aug. 2021<br>
          Worked on technological term recognition and hypernym/hyponym prediction on patent texts, under the supervision of [Kim Gerdes](https://gerdes.fr/).
  - block: markdown
    id: education
    design:
      columns: '1'
    content:
      title: Education
      text: |-
        - **PhD Candidate in Computer Science**, Inria Paris (ALMAnaCH Team) and Sorbonne Université, Paris, France, 2023–present<br>
          Industrial PhD conducted in collaboration with Qatent (now part of Questel). Thesis: *Self-Supervised Patent Representations: Learning, Retrieval, and Semantic Exploration*.<br>
          Supervisors: [Benoît Sagot](https://pauillac.inria.fr/~sagot/), [Éric de la Clergerie](https://moca.inria.fr/people-en.html), and [Kim Gerdes](https://gerdes.fr/).

        - **Master 2 in Artificial Intelligence**, Université Paris-Saclay, Orsay, France, 2020–2021<br>
          GPA: 16.7/20, ranked 1/17. Main coursework included generative models, graphical models, natural language processing, multilingual NLP, and advanced optimisation.

        - **Engineering Diploma**, [ENSIIE - L'École Nationale Supérieure d'Informatique pour l'Industrie et l'Entreprise](https://www.ensiie.fr/), Évry-Courcouronnes, France, 2018–2021<br>
          Engineering curriculum in applied mathematics and computer science.

        - **Bachelor in Information and Computing Science**, [Xidian University](https://en.wikipedia.org/wiki/Xidian_University), Xi’an, China, 2015–2018<br>
          GPA: 3.60/4.0. Main coursework included mathematical analysis, matrix theory, optimisation, functional analysis, probability theory, and statistics.
  - block: markdown
    id: teaching
    design:
      columns: '1'
    content:
      title: Teaching
      text: |-
        - **Part-time Lecturer, Introduction to Natural Language Processing in English**, [Institut national des langues et civilisations orientales (INALCO)](https://www.inalco.fr/), Sep. 2024-May 2025<br>
          Lecturer for the course *Introduction to Natural Language Processing in English*, a master's-level course for students in the [PluriTAL program](https://plurital.org/).

        - **Teaching Assistant, Introduction to Machine Learning**, [Université Paris-Saclay](https://www.universite-paris-saclay.fr/en), Sep. 2024-Dec. 2024<br>
          Assisted in teaching and supporting the L3 undergraduate course *Introduction to Machine Learning*, taught by [François Landes](https://perso.lisn.upsaclay.fr/flandes/), including labs, assignments, and student guidance.
  - block: markdown
    id: service
    design:
      columns: '1'
    content:
      title: Academic Service
      text: |-
        - **Reviewer:** EMNLP 2026; INLG 2023.
        - **Student Volunteer:** SIGIR 2022.
---
