---
already_read: true
date: '2026-12-23'
link: https://m-clark.github.io/posts/2026-11-05-identity-resolution/
read_priority: 0
relevance: 5
source: Data Elixir
tags:
- Data_Engineering
type: Content
upload_date: '2026-12-23'
---

https://m-clark.github.io/posts/2026-11-05-identity-resolution/

## Summary

This post explores the statistical foundations, practical challenges, and modern tools for identity resolution (record linkage), emphasizing scalable probabilistic methods and the role of AI.

**Core problem**
- Identity resolution merges messy, duplicate records (e.g., typos, varying addresses) into single entities.

**Statistical foundation (Fellegi-Sunter model)**
- Uses a mixture model to estimate match (*m*) and non-match (*u*) probabilities for field comparisons.
- Match weights calculated as *log₂(m/u)*, acting as Bayes factors (e.g., matching birth month yields ~12x higher match likelihood).
- Weights are additive across fields, assuming conditional independence (correlated fields require merging/dropping).
- *m* estimated via EM; *u* estimated from random non-match pairs (e.g., 3/1000 birthdate matches → *u* = 0.003).

**Blocking (scalability)**
- Reduces O(n²) pairwise comparisons (e.g., 1.6M records → trillions of pairs) to millions via rules (e.g., last name + DoB).
- Data quality issues (e.g., placeholder names/DoBs) can inflate useless comparisons.
- **Blocking for prediction** (avoid missing true matches) vs. **blocking for estimation** (ensure mix of matches/non-matches for EM).

**Clustering & survivorship**
- Pairwise scores thresholded (e.g., ≥0.95) to form clusters, resolved via domain rules (e.g., prefer recent/complete addresses).
- Transitivity may merge records indirectly (A≈B≈C → A≈C even if A↛C).
- Deduplication (single table) vs. record linkage (multiple tables) share core methods.

**Evaluation**
- Unsupervised: no ground truth; evaluate via match probability distributions, cluster sizes.
- Human review on stratified sample (oversampling near-threshold pairs) showed recall ~0.8–0.9 (2.5x deterministic baseline), precision ~0.5–0.65 (→>90% when non-name fields matched).
- AI (LLM) review agreed with humans ~85%, resolved ambiguous cases ("not enough info").

**AI in identity resolution**
- LLMs (e.g., Claude Haiku) can classify pairs cheaply (~$200 vs. $3K for frontier models) but lack transparency.
- Jev (LLM classifier) offers fast, structured decisions with probabilities/confidence scores.
- AI complements (not replaces) statistical models: still needs blocking, clustering, and survivorship rules.

**Tools & libraries**
- **Full pipelines**: Splink (Python, Fellegi-Sunter at scale), fastLink (R), reclin2 (R), dedupe (Python, active learning).
- **Comparisons**: rapidfuzz (Python), stringdist (R).
- **Scalable blocking**: faiss (embedding-based), zoomerjoin (R, fuzzy joins).

**Key takeaway**
- Statistical methods (e.g., Splink) are scalable and cost-effective; AI augments but doesn’t replace blocking, clustering, or domain logic.

## Links

- [Splink: Probabilistic Record Linkage at Scale](https://moj-analytical-services.github.io/splink/) : Official documentation and resources for Splink, a Python library for probabilistic record linkage using the Fellegi-Sunter model. It is highlighted in the content as a key tool for scalable identity resolution.
- [fastLink: Fellegi-Sunter Record Linkage in R](https://github.com/kosukeimai/fastLink) : GitHub repository for fastLink, an R package implementing the Fellegi-Sunter model for record linkage with EM algorithm. Mentioned as a tool for handling missing data and as an alternative to Splink.
- [Robin Linacre's Blog: m and u Values in Record Linkage](https://www.robinlinacre.com/m_and_u_values/) : A detailed blog post explaining the m and u values in the Fellegi-Sunter model, which are critical for calculating match weights in record linkage. Referenced as a great reference in the content.
- [reclin2: General Toolkit for Record Linkage in R](https://github.com/djvanderlaan/reclin2) : GitHub repository for reclin2, an R toolkit for blocking, comparison, and classification in record linkage. Described as useful for learning the steps or smaller problems.
- [rapidfuzz: Fast Fuzzy String Matching](https://github.com/rapidfuzz/RapidFuzz) : GitHub repository for rapidfuzz, a Python library for fast fuzzy string matching. Mentioned as a successor to fuzzywuzzy and used for string comparisons in identity resolution.


## Topics

![[topics/Model/Fellegi Sunter]]

![[topics/Library/fastLink]]

![[topics/Library/rapidfuzz]]

![[topics/Library/stringdist]]

![[topics/Library/zoomerjoin]]

![[topics/Library/dedupe]]

![[topics/Concept/Entity Resolution]]

![[topics/Library/Splink]]

![[topics/Model/Jev]]

![[topics/Tool/FAISS]]