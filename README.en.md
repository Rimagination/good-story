<p align="center">
<picture>
  <source srcset="assets/good-story-integrated-banner-1280.webp" type="image/webp">
  <img src="assets/good-story-integrated-banner-1280.png" alt="Good Story hero" width="920" decoding="async">
</picture>
</p>

<div align="center">

# Good Story

[简体中文](./README.md) · **English**

**Scientific writing from results and figures.**<br>
Give the agent a draft or a set of figures. It helps identify the central claim, order the evidence and flag conclusions that go beyond the data.

[Quick start](#quick-start) · [Examples](#examples) · [Limits](#limits) · [References](#references)

<p align="center">
  <img alt="License MIT" src="https://img.shields.io/badge/License-MIT-1F5E4A?style=for-the-badge">
  <img alt="Hosts Codex and Claude Code" src="https://img.shields.io/badge/Hosts-Codex%20%7C%20Claude%20Code-D9A441?style=for-the-badge">
  <img alt="Status Mature" src="https://img.shields.io/badge/Status-Mature-6B8F71?style=for-the-badge">
</p>

</div>

## From Figures to a Central Claim

If you have results, models, interviews or a draft but cannot decide which figure to show first, identify the question each piece of evidence answers. Keep negative results, limitations and alternative explanations in view.

### See Examples

If you want to see what the skill actually changes, start with:

- [Before / After examples](examples/before-after.md): abstract framing, figure order, scattered results, and overclaimed discussion.
- [Field mini cases](examples/field-mini-cases.md): ecology, remote sensing, AI4Science, social science, and biomedical calibration.
- [Examples index](examples/README.md): start here if you are not sure which example fits your task.

## Quick Start

Codex:

```bash
git clone https://github.com/Rimagination/good-story.git ~/.codex/skills/good-story
```

Claude Code:

```bash
git clone https://github.com/Rimagination/good-story.git ~/.claude/skills/good-story
```

Other agents can use `SKILL.md` as the main workflow and `references/` as on-demand method cards.

### Method Sources

After installation, try these hypothetical figure captions.

```text
Use $good-story to check this claim. Figure 1 shows cooler parks than nearby streets.
Figure 2 shows lower temperatures under denser canopies. My draft credits transpiration.
List what each figure supports, what is missing and how to narrow the claim.
```

**Check the response** It should preserve the temperature difference and explain why the two figures alone cannot establish which cooling mechanism dominates.

## Examples

### When To Use It

| Your situation | Use it to |
|---|---|
| Many results, no clear main line | Find the strongest central contribution and 2-4 candidate stories |
| Manuscript reads like lab chronology | Reorder Introduction, Results, Discussion, and figure order |
| Abstract or title feels weak | Compress context, gap, key evidence, claim, and implication |
| Figures do not carry the reader | Turn figures into an evidence ladder |
| Aiming for a stronger journal | Test tension, turn, audience, field consequence, and review risk |
| Worried about overclaiming | Check whether causal, mechanistic, general, clinical, or policy language is supported |
| Preparing submission, cover letter, or rebuttal | Surface likely reviewer objections and repair paths |
| Writing across fields | Calibrate the field's artifacts, evidence standards, and claim verbs first |

### Copy These Prompts

Shortest entry:

```text
Use $good-story to find the strongest scientific story in these results and explain why it works:
[paste results, figures, abstract, or draft]
```

More stable entry:

```text
Field:
Target journal or audience:
Available results / figures:
Claim I want to make:
Weakest point:
Negative results or limitations:
Target: abstract / introduction / results order / discussion / cover letter / rebuttal
```

Common tasks:

```text
Use $good-story to reorder this figure list so every figure advances a claim:
[figure list]
```

```text
Use $good-story to check this abstract for overclaiming and rewrite it if needed:
[abstract]
```

```text
Use $good-story to turn these scattered results into 3 ranked candidate stories:
[results]
```

```text
Use $good-story to do domain calibration first, then tell me how this remote sensing / AI4Science / social science / biomedical result should be framed:
[materials]
```

More copyable templates live in [templates/README.md](templates/README.md), including story diagnosis, abstract rewrite, figure order, field calibration, and rebuttal preparation.

### Field Use

`good-story` is not ecology-only and not limited to the fields below. The table shows what different users should calibrate first.

| Field | Calibrate first |
|---|---|
| Ecology | Scale, site, organism, interaction, disturbance context, and limits on generality |
| Remote sensing | Pixels, products, retrieval algorithms, validation, error propagation, and earth-system meaning |
| AI4Science | Leakage, out-of-distribution generalization, physical constraints, ablations, and prospective validation |
| Social science | Constructs, sampling, identification, context, and rival explanations |
| Biomedical research | Mechanism, preclinical evidence, clinical association, surrogate endpoints, patient benefit, and safety |
| Other fields | Native artifact, evidence hierarchy, claim verb ladder, audience contract, and review risk |

## What You Get

The usual output is a `Good Story Card`:

```markdown
**Best story:** ...
**Why this story works:** ...
**Story spine:** ...
**Evidence map:** ...
**Weak points:** ...
**Rewrite targets:** ...
```

When cross-domain transfer matters, it can also include:

```markdown
**Domain calibration:** ...
**Native artifact:** ...
**Local evidence standard:** ...
**Claim verb level:** ...
**Main review risk:** ...
```

## Limits

`good-story` can make a paper's story stronger, but it should not invent field consensus, hide negative results, turn correlation into causation, or inflate narrow evidence into a universal conclusion.

It also should not make every result look "high impact." If the strongest honest story is a boundary condition, negative result, method limitation, or narrower mechanism, it should narrow the story until it can stand.

The cleanest story is not always the best story. If a negative result, failed experiment, limitation, or alternative explanation changes the interpretation, it belongs in the story's evidence boundary.

## Advanced Usage

### Start Here

| What you want | Go here |
|---|---|
| Understand why story matters | [Why Story Matters](#why-story-matters) |
| Decide whether this fits your task | [When To Use It](#when-to-use-it) |
| Copy a prompt and start | [Copy These Prompts](#copy-these-prompts) |
| See what it changes | [See Examples](#see-examples) |
| Work across fields | [Field Use](#field-use) |
| Use fuller templates | [templates/README.md](templates/README.md) |
| Check expected output shape | [docs/OUTPUT_SPEC.md](docs/OUTPUT_SPEC.md) |
| Release or extend the product | [RELEASE.md](RELEASE.md) / [CONTRIBUTING.md](CONTRIBUTING.md) |

### Why Story Matters

Research writing is not a chronological lab log. A paper is read by people with limited attention, high standards, and legitimate skepticism: editors need to see why the work deserves review, reviewers need to inspect the evidence chain, and field readers need to leave with one clear new understanding.

That is why scientific-writing sources keep returning to story. Mensh & Kording center the paper around one contribution, Sanes argues that scientific articles benefit from story construction, and Nature Masterclasses treats storyline and key conclusions as a major writing challenge for researchers. [2][5][24][25] But story is not license to invent drama. Nature Methods gives the necessary caution: narrative can aid understanding, but the pursuit of a perfect story can encourage cherry-picking, obscured failed experiments, or hidden uncertainty. [16] The boundary condition for `good-story` is therefore simple: story must organize evidence, not perform in place of it.

### How It Differs From Polishing

Polishing makes sentences smoother. `good-story` first tests whether the story can stand.

1. **It finds tension before wording.** A good story moves from what the field believed or needed, to what was blocked, to what the evidence now lets readers believe. [1][2][5]
2. **It turns figures into an evidence ladder.** Each figure or analysis should make the next claim more believable, not merely report what happened next in the lab. [2][4]
3. **It calibrates claims to evidence.** It checks whether correlation, local evidence, preclinical findings, benchmarks, or narrow cases are being inflated. [9][16][17][18][19]
4. **It calibrates the domain before telling the story.** Ecology, remote sensing, AI4Science, social science, biomedicine, and other fields have different evidence standards and review risks.
5. **It learns from both classic problems and modern framing.** Classic papers often teach problem power; recent papers often teach how busy readers are guided. [20][21][22][23]

It also tests the audience contract. Editors need to see the stakes, reviewers need to inspect the logic, and field readers need to remember the contribution. A good story should serve all three without hiding uncertainty.

### How It Works

1. Inventory the material: results, figures, methods, controls, negative results, limitations, and audience.
2. Generate candidate stories: protagonist, antagonist, turn, and resolution.
3. Choose the strongest honest story, not the most dramatic one.
4. Reorder evidence so every result advances the central claim.
5. Check claim, evidence, warrant, qualifier, and rebuttal.
6. Return concrete rewrite targets for title, abstract, section order, figure order, or key paragraphs.

### What Counts As A Good Story

A good research story should pass these checks:

1. **It is true.** It does not let story outrun evidence.
2. **It has tension.** It resolves a real gap, contradiction, bottleneck, or unknown.
3. **It has a turn.** At least one result changes what the reader can believe.
4. **It has an evidence ladder.** Each result makes the central claim more credible.
5. **It is calibrated.** The scope of the claim matches the scope of the evidence.
6. **It is memorable.** A reader can carry it away in one sentence.
7. **It survives review.** It handles limitations, rival explanations, and negative results.

### Method Sources

This is not just a prompt bundle. It turns scientific-writing advice from reliable sources into reusable agent workflow:

| Source line | What this project uses |
|---|---|
| Schimel [1] | OCAR story structure; science writing needs story |
| Mensh & Kording [2] | One central contribution, recursive structure, claim-driven results |
| Gopen & Swan [3] | Reader expectations, old-before-new, stress position |
| Whitesides [4] | Build the paper from outline and figures, not experiment chronology |
| Sanes [5] | Scientific articles are constrained by truth but benefit from story construction |
| Heard / Cargill & O'Connor [11][12] | Writing is a trainable revision practice; Results turn data into knowledge |
| Swales / CARS [6] | Introductions establish territory, niche, and contribution |
| Olson / ABT [7] | And, But, Therefore as compressed narrative tension |
| Graff & Birkenstein [13] | New claims should answer an existing scholarly conversation |
| Montagnes et al. / Waterloo [14][15] | Work backward from conclusions and use narrative arc to structure the paper |
| Toulmin / Craft of Research [8][9] | Claim, evidence, warrant, qualifier, rebuttal |
| Heilmeier Catechism [10] | Proposals need goals, audience, risks, and success criteria |
| EQUATOR / anti-spin / avoid hype [17][18][19] | Transparent reporting, limitations, negative results, and no over-interpretation |
| High-impact paper patterns [20][21][22][23] | Reusable story structures from classic and high-impact papers |
| Nature Masterclasses [24][25] | Storyline, key conclusions, audience purpose, and why memorable communication matters in a crowded literature |
| Nature Methods [16] | The caution that narrative can illuminate science but must not become an excuse for cherry-picking or hiding uncertainty |

### Quality Checks

`evals/` contains regression scenarios for checking whether the skill works reliably across tasks, not just whether the README sounds good:

- [Evaluation guide](evals/README.md): how to run scenarios and judge pass/fail.
- [Fresh-session runbook](evals/fresh-session-runbook.md): how to run fresh sessions, score answers, and record failures.
- [Evaluation scenarios](evals/scenarios.md): abstract diagnosis, figure order, AI4Science, biomedical overclaiming, social science, remote-sensing Chinese output, early candidate stories, rebuttal preparation, and source depth.
- [Real material smoke tests](evals/real-material-smoke-tests.md): six full-text-informed paraphrased public-material cases across ecology, remote sensing, AI4Science, social science, biomedical research, and earth system science.
- [Current baseline](evals/baseline-2026-06-02.md): manual dry-run results and remaining risks for the nine scenarios.
- [Fresh-session run record](evals/fresh-session-run-2026-06-02.md): recorded fresh-session results for the nine evaluation scenarios and six real-material smoke tests.
- [Maturity audit](evals/maturity-audit-2026-06-02.md): current Mature evidence gate and public-publication status.
- [Mature evidence ledger](evals/mature-evidence-2026-06-02.md): counted 15+ case evidence and external reviewer evidence.
- [Public external feedback cases](evals/public-external-feedback-cases.md): three public peer-review/author-response records.

Current status: publicly released, with the Mature evidence gate satisfied. Static product validation passes, nine evaluation scenarios plus six cross-domain real-material smoke tests passed in fresh sessions, and three public external reviewer records satisfy the non-author reviewer evidence threshold. Direct user-trial feedback remains worth collecting separately.

Run the static product checks with [validate-product.ps1](scripts/validate-product.ps1):

```powershell
.\scripts\validate-product.ps1
```

Check the stricter Mature evidence gate with [validate-mature.ps1](scripts/validate-mature.ps1):

```powershell
.\scripts\validate-mature.ps1
```

### Release Checklist

For product-level release checks, see [RELEASE.md](RELEASE.md). It covers user entry, skill behavior, examples, evaluations, references, static checks, and the distinction between Draft, Beta, Release candidate, and Mature.

### User Docs

- [FAQ](docs/FAQ.md): common questions about use, scope, languages, and failure modes.
- [Output spec](docs/OUTPUT_SPEC.md): expected story card, field calibration, candidate story, figure-order, and rebuttal formats.
- [Roadmap](docs/ROADMAP.md): current Mature evidence gate, public-publication status, and follow-up user-feedback plan.

### Contributing

Before adding field calibration packs, examples, evaluation scenarios, or sources, read [CONTRIBUTING.md](CONTRIBUTING.md). Version changes are tracked in [CHANGELOG.md](CHANGELOG.md).

### Project Structure

```text
good-story/
  SKILL.md
  README.md
  RELEASE.md
  CONTRIBUTING.md
  CHANGELOG.md
  agents/
    openai.yaml
  assets/
    good-story-integrated-banner-1280.webp
    good-story-integrated-banner-1280.png
  examples/
    README.md
    before-after.md
    field-mini-cases.md
  evals/
    README.md
    fresh-session-runbook.md
    scenarios.md
    real-material-smoke-tests.md
    baseline-2026-06-02.md
    fresh-session-run-2026-06-02.md
    maturity-audit-2026-06-02.md
  templates/
    README.md
    story-diagnosis.md
    abstract-rewrite.md
    figure-order.md
    field-calibration.md
    rebuttal-prep.md
  docs/
    FAQ.md
    OUTPUT_SPEC.md
    ROADMAP.md
  scripts/
    validate-product.ps1
  references/
    story-principles.md
    story-learning-strategy.md
    terminology-style.md
    framework-governance.md
    overclaim-calibration.md
    cross-domain-transfer.md
    ecology-story-exemplars.md
    exemplar-paper-patterns.md
    source-map.md
```

`SKILL.md` is the main workflow. `references/` contains method cards loaded only when needed. A fuller source map lives in `references/source-map.md`.

### Related Project

- [Rimagination/good-question](https://github.com/Rimagination/good-question): sharpens rough directions into research questions worth pursuing. `good-question` helps decide whether a question deserves work; `good-story` helps turn existing evidence into a defensible paper story.

<a id="references--参考文献"></a>

## References

These sources inform the methods used by this skill.

1. Schimel, J. (2011/2012). *Writing Science: How to Write Papers That Get Cited and Proposals That Get Funded*. Oxford University Press. https://www.oupjapan.co.jp/en/products/detail/9759?language=en
2. Mensh, B., & Kording, K. (2017). Ten simple rules for structuring papers. *PLOS Computational Biology*. https://doi.org/10.1371/journal.pcbi.1005619
3. Gopen, G. D., & Swan, J. A. (1990). The Science of Scientific Writing. *American Scientist*. https://plantscience.psu.edu/research/labs/guiltinan/resources/readings-in-scientific-method-and-writing/the-science-of-scientific-writing/view
4. Whitesides, G. M. (2004). Whitesides' Group: Writing a Paper. *Advanced Materials*. https://www.gmwgroup.harvard.edu/publications/whitesides-group-writing-paper
5. Sanes, J. R. (2019). Point of View: Tell me a story. *eLife*. https://doi.org/10.7554/eLife.50527
6. Swales, J. M. CARS model, summarized by Purdue OWL. Creating a Research Space. https://owl.purdue.edu/owl/graduate_writing/introduction_to_writing/documents/getting-started-with-grad-writing/cars-model-activity.pdf
7. Olson, R. ABT framework, summarized by MIT Communication Lab. Scientific Storytelling. https://mitcommlab.mit.edu/cee/commkit/scientific-storytelling/
8. Booth, W. C., Colomb, G. G., Williams, J. M., Bizup, J., & FitzGerald, W. T. *The Craft of Research*. University of Chicago Press. https://press.uchicago.edu/ucp/books/book/chicago/C/bo215874008
9. Toulmin argument model, summarized by Purdue OWL. https://owl.purdue.edu/owl/general_writing/academic_writing/historical_perspectives_on_argumentation/toulmin_argument.html
10. DARPA. The Heilmeier Catechism. https://www.darpa.mil/about/heilmeier-catechism
11. Heard, S. B. *The Scientist's Guide to Writing*. Princeton University Press. https://books.google.com/books?vid=ISBN0691170215
12. Cargill, M., & O'Connor, P. *Writing Scientific Research Articles: Strategy and Steps*. https://discover.library.unt.edu/catalog/b4216372
13. Graff, G., & Birkenstein, C. *They Say/I Say: The Moves That Matter in Academic Writing*. https://books.google.com/books/about/They_Say_I_Say.html?id=gjuuKQEACAAJ
14. Montagnes, D. J. S., Montagnes, E. I., & Yang, Z. (2021/2022). Finding your scientific story by writing backwards. *Marine Life Science & Technology*. https://doi.org/10.1007/s42995-021-00120-z
15. University of Waterloo Writing and Communication Centre. Engaging storytelling in science writing. https://uwaterloo.ca/writing-and-communication-centre/engaging-storytelling-science-writing
16. Nature Methods. (2013). Should scientists tell stories? https://doi.org/10.1038/nmeth.2726
17. Nature Biomedical Engineering. (2017). Avoid hype. https://doi.org/10.1038/s41551-017-0151-4
18. EQUATOR Network. How to write a great research paper using reporting guidelines. https://www.equator-network.org/toolkits/writing-research/
19. Boutron, I., et al. (2010). Reporting and Interpretation of Randomized Controlled Trials With Statistically Nonsignificant Results for Primary Outcomes. *JAMA*. https://pubmed.ncbi.nlm.nih.gov/20501928/
20. Watson, J. D., & Crick, F. H. C. (1953). Molecular Structure of Nucleic Acids. *Nature*. https://doi.org/10.1038/171737a0
21. Hanahan, D., & Weinberg, R. A. (2000). The Hallmarks of Cancer. *Cell*. https://pubmed.ncbi.nlm.nih.gov/10647931/
22. Jinek, M., et al. (2012). A programmable dual-RNA-guided DNA endonuclease in adaptive bacterial immunity. *Science*. https://pubmed.ncbi.nlm.nih.gov/22745249/
23. Jumper, J., et al. (2021). Highly accurate protein structure prediction with AlphaFold. *Nature*. https://doi.org/10.1038/s41586-021-03819-2
24. Nature Masterclasses. Writing a Research Paper 2nd Edition. https://www.nature.com/masterclasses/writing-a-research-paper-2nd-edition/26698806
25. Nature Masterclasses. Narrative Tools for Researchers. https://www.nature.com/masterclasses/narrative-tools-for-researchers/18760532

<p align="right"><a href="#good-story">Back to top</a></p>

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fgood-story&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fgood-story&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fgood-story&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/good-story">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Fgood-story&type=date&legend=top-left)
