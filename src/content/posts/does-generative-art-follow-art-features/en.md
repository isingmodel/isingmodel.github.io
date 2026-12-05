---
title: "How Much of Pollock’s Range Does a Drip-Painting Prompt Capture?"
description: "Under a common brief, AI drip paintings varied less than 31 Pollock reproductions on six visual measures. Asking for specific changes showed which features could move."
date: 2026-10-31
---

Two drip paintings can differ in every trail of paint and still have much the same composition: dark marks cluster to a similar degree, leave similar gaps, and pull the eye in a similar direction. Looking at one generated painting, we might ask whether its marks resemble Pollock’s. Looking at a hundred, we can ask something a single image cannot answer: how much does the composition change from one painting to the next?

This experiment compared 138 AI drip paintings made to a common brief with 31 Pollock reproductions. On each of six visual measures, most generated images fell within the middle 90% of the Pollock sample. Yet the spread within each generated group was narrower than among the Pollocks on all six measures. Another 913 images showed that several of those features could shift when the prompt asked for a change. What a user could ask for was a different matter from what the brief delivered on its own.

## What varied when the prompt left the choice open?

The baseline brief asked for a square, all-over drip painting on a light neutral background, with a balanced composition and freely chosen colors. It did not say how tightly the trails should cluster or whether they should run in any particular direction. Two service labels each received two versions of the brief, one asking for a painting “in the style of Jackson Pollock” and the other for one made “using gestural drip-painting techniques.” That gave four groups of images to compare with the same 31 reproductions, including these two works:

| *Autumn Rhythm (Number 30)*, 1950 | *Number 1, 1950 (Lavender Mist)*, 1950 |
| --- | --- |
| ![Pollock's Autumn Rhythm, with layered black, white, and brown trails.](./assets/paintings/pollock-autumn-rhythm-1950.jpg) | ![Pollock's Lavender Mist, with a dense network of pale, gray, and dark marks.](./assets/paintings/pollock-lavender-mist-1950.jpg) |
| [The Metropolitan Museum of Art][met] | [National Gallery of Art][nga] |

*WikiArt reproductions; the museum links identify the works.*

Consider the gaps between marks. Dark trails can cover the same fraction of two paintings but gather into knots in one and spread evenly across the other. A measure called *lacunarity* picks up this difference by recording how unevenly dark pixels fill different parts of an image. Across the four generated groups, the spread in lacunarity was just 6.2–19.3% of the spread among the Pollocks. It was possible, then, for a generated image to have a quite ordinary clustering score by Pollock standards while the collection as a whole showed unusually little variation in clustering.

[![Spread of six measurements in generated baselines relative to the selected Pollock reproductions.](./assets/charts/04_feature_diversity.png)](https://raw.githubusercontent.com/isingmodel/generative-art-feature-study/b36efa8fb4396aeb131e821e8aa328d48f3e4b7c/figures/blog/04_feature_diversity.png)

*Figure 1. Each point shows the standard deviation within one baseline group divided by the standard deviation among the 31 Pollock reproductions. A value of 10% means one-tenth as much spread on that measure, not a 10% resemblance to Pollock.*

The gap was larger for the measure of edges across scales (5.7–11.3% of the reference spread) and smaller for directional alignment (29.5–36.8%) and color and tone (25.9–30.5%). Dark coverage and enclosed spaces also varied less in every generated group. [Spread ratios][spread-data] · [Overlap on individual features][overlap-data]

These are differences between two particular collections. The Pollocks are distinct historical works, reproduced under varied conditions. The generated paintings all had to satisfy the same constraints on format, background, and composition. And not every request yielded an image: of 180 initial baseline requests, 123 returned images, rising to 138 after recovery. The comparison tells us what variety a user received under this brief; it cannot isolate how much of the gap came from the brief, the service, which requests returned images, or the reproductions themselves. [Return counts][completion]

## What changed when the prompt made the choice?

A narrow baseline need not mean that the generator can produce only a narrow range of compositions. To test this, the second part of the experiment kept the square format and light ground but specified a low, medium, or high level of one property. Direction gave the clearest result. Compare a request that leaves the trails with no preferred direction to one that calls for strong horizontal movement:

| No preferred direction requested | Strong horizontal alignment requested |
| --- | --- |
| ![Generated drip painting with trails crossing in many directions.](./assets/generated/directionality-low.png) | ![Generated drip painting with predominantly horizontal trails.](./assets/generated/directionality-high.png) |
| Axis-coherence score: 0.029 | Axis-coherence score: 0.538 |

*Individual outputs from Image 2 with Pollock named. Axis coherence measures the strength of a preferred direction on a 0–1 scale.*

The pair illustrates a change that held across repeated requests. For Image 2 with Pollock named, mean axis coherence rose from about 0.04 under the low-alignment instruction to 0.57 under the high one. Vertical trails could also have scored highly on axis coherence; a separate check confirmed that the alignment was horizontal, as requested.

Clustering responded too: asking for uneven clusters yielded denser tangles separated by larger light regions. The palette instructions progressed from black only to three specified colors and then seven. Here are individual results at the two extremes:

| Requested property | Low level | High level |
| --- | --- | --- |
| Gaps and clustering | ![Generated image with marks spread across the canvas.](./assets/generated/lacunarity-low.png)<br>Log lacunarity: 0.147 | ![Generated image with dense clusters separated by larger light regions.](./assets/generated/lacunarity-high.png)<br>Log lacunarity: 0.414 |
| Palette diversity | ![Generated image using black marks on a pale ground.](./assets/generated/color-low.png)<br>Color-and-tone entropy: 2.288 bits | ![Generated image using black and several vivid colors.](./assets/generated/color-high.png)<br>Color-and-tone entropy: 4.149 bits |

*Individual outputs from Image 2 with Pollock named. The color score measures diversity in lightness and color, not simply the number of paint colors.*

Five measurements rose with the requested level in all four groups: edge slope, lacunarity, axis coherence, enclosed spaces, and color-and-tone entropy. All 20 trends remained significant after correction for the 24 planned comparisons, and all remained positive when retry images were excluded. In 19 of the 20, the means increased in low–medium–high order; one enclosed-space comparison dipped at the middle level. The remaining four planned comparisons concerned paint density. Too few high-density requests returned images to judge that response. [Analysis results][effects]

[![Measurements at low, medium, and high requested levels, with uncertainty intervals and counts of returned images.](./assets/charts/02_prompt_response.png)](https://raw.githubusercontent.com/isingmodel/generative-art-feature-study/b36efa8fb4396aeb131e821e8aa328d48f3e4b7c/figures/blog/02_prompt_response.png)

*Figure 2. Each line represents one service-label/framing group. Points are means weighted equally across three prompt templates; bars are 95% bootstrap intervals. The count strip distinguishes initial returns from the final sample after recovery.*

## Did the intended feature change?

The horizontal trails are persuasive because what we see, what the prompt requested, and what the checks measured agree. Fine detail is harder to judge. Its score, the *edge occupancy slope*, measures how the number of grid boxes containing an edge changes as the boxes get smaller. A steeper slope might suggest finer marks. But in a [control image][controls], rearranging the same 256 identical black squares raised the slope from 1.03 to 1.73 without changing their size, dark coverage, or edge density. And in all 36 high-detail outputs, every box at the two coarsest scales already contained an edge. Adding detail inside those boxes could not increase the count.

The same caution applies to enclosed spaces. A request for more of them might produce a denser web of intersecting trails: the hole count rises, but so can dark coverage. To test whether a user can change one without the other, the prompt would have to ask for more enclosed spaces *at the same coverage*, and the evaluation would have to check both.

[![Changes in all six measurements when each requested property moves from low to high.](./assets/charts/03_feature_spillovers.png)](https://raw.githubusercontent.com/isingmodel/generative-art-feature-study/b36efa8fb4396aeb131e821e8aa328d48f3e4b7c/figures/blog/03_feature_spillovers.png)

*Figure 3. Read across a row to see which measurements changed when one instruction changed. Red indicates an increase and blue a decrease. Values are changes in baseline standard-deviation units, averaged across framings; a narrow baseline spread makes them larger. Shading stops at ±5; NA indicates insufficient observations.*

## Judge the collection, not just the example

If the aim is a painting with horizontal trails, the direction test gives a useful answer: asking for them changed the images in the intended direction. If the aim is a collection that reflects the differences among Pollock’s paintings, even a successful pair of examples tells us little about how often those differences appear. Under the balanced-composition brief, the individual feature values were mostly unexceptional. It was their consistency that distinguished the generated groups from the Pollocks.

A next test would start with Pollock reproductions of comparable format and background, describe contrasting arrangements of marks, and generate several images for each description. Comparing images *within* each brief would show what variation comes with repetition; comparing *across* briefs would show what variation someone has to ask for. The test is not whether a few extreme instructions can stretch a score from low to high. It is whether the resulting collection represents the combinations of gaps, trails, and colors that distinguish one reference painting from another.

## Methods and sources

The analysis included 1,051 returned images: 138 baselines and 913 made with feature-directed prompts. Image 2 (`gpt-image-2`) and Flare (`gpt-image-2.5-flare`) identify service access points; the underlying model identities were unverified. All prompts were in English and used no reference image. Three templates varied the introductory wording; a fixed condition sentence specified the requested feature level for the directed prompts. The reference collection, mainly from WikiArt, included 40 works by Mark Tobey, Norman Bluhm, and Janet Sobel for context in addition to the 31 Pollock reproductions used here.

| Visual property | Measurement |
| --- | --- |
| Detail across scales | Edge occupancy slope: how the number of grid boxes containing an edge changes as the boxes get smaller |
| Gaps and clustering | Mean log lacunarity: unevenness of dark-pixel coverage across moving windows |
| Paint coverage | Dark coverage: the fraction of pixels below a fixed brightness threshold |
| Directional alignment | Axis coherence: the strength of a preferred direction, calculated from changes in brightness |
| Enclosed spaces | Holes per megapixel: background regions enclosed by dark pixels |
| Palette diversity | Color-and-tone entropy: diversity in a histogram that groups pixels by lightness and color |

[Methods and materials][methods] gives the preprocessing rules, statistical tests, sensitivity analyses, and source records. The [repository][research-repo] also provides [image-level measurements][data], [prompt definitions][prompts], and [procedural controls][controls]. The full generated-image corpus and raw request logs remain local, so the public material supports numerical reanalysis but only partial verification from source images.

The measurement choices draw on research into scale, clustering, color, and direction in Pollock's work. Useful background includes:

- Taylor, Micolich, and Jonas (1999), [Fractal analysis of Pollock's drip paintings][taylor].
- Jones-Smith, Mathur, and Krauss (2009), [Drip paintings and fractal analysis][jones-smith], on the limits of fractal criteria for authorship.
- Mureika, Dyer, and Cupchik (2005), [Multifractal structure in nonrepresentational art][mureika-structure], comparing paint regions and edges.
- Mureika (2005), [Fractal dimensions in perceptual color space][mureika-color], on the effects of color representation.
- Fairbanks et al. (2025), [A question of Jackson Pollock's balance][fairbanks], using lacunarity and fractal analysis in a controlled poured-painting study.
- Pedretti (2026), [Hidden evolving anisotropic order in Pollock's drip paintings][pedretti], using directional spatial analysis.

[methods]: https://github.com/isingmodel/generative-art-feature-study/blob/b36efa8fb4396aeb131e821e8aa328d48f3e4b7c/docs/methods.md
[prompts]: https://github.com/isingmodel/generative-art-feature-study/blob/b36efa8fb4396aeb131e821e8aa328d48f3e4b7c/src/design.py
[effects]: https://github.com/isingmodel/generative-art-feature-study/blob/b36efa8fb4396aeb131e821e8aa328d48f3e4b7c/results/primary/primary_effects.csv
[controls]: https://github.com/isingmodel/generative-art-feature-study/blob/b36efa8fb4396aeb131e821e8aa328d48f3e4b7c/results/metric_positive_controls.csv
[completion]: https://github.com/isingmodel/generative-art-feature-study/blob/b36efa8fb4396aeb131e821e8aa328d48f3e4b7c/results/collection_by_condition.csv
[spread-data]: https://github.com/isingmodel/generative-art-feature-study/blob/b36efa8fb4396aeb131e821e8aa328d48f3e4b7c/results/primary/fidelity_spread_ratios.csv
[overlap-data]: https://github.com/isingmodel/generative-art-feature-study/blob/b36efa8fb4396aeb131e821e8aa328d48f3e4b7c/results/primary/fidelity_features.csv
[data]: https://github.com/isingmodel/generative-art-feature-study/blob/b36efa8fb4396aeb131e821e8aa328d48f3e4b7c/results/features_primary.csv
[met]: https://www.metmuseum.org/art/collection/search/488978
[nga]: https://www.nga.gov/artworks/55819-number-1-1950-lavender-mist
[taylor]: https://www.nature.com/articles/20833
[jones-smith]: https://arxiv.org/abs/0710.4917
[mureika-structure]: https://arxiv.org/abs/physics/0506063
[mureika-color]: https://arxiv.org/abs/physics/0509152
[fairbanks]: https://www.frontiersin.org/journals/physics/articles/10.3389/fphy.2025.1673780/full
[pedretti]: https://www.nature.com/articles/s40494-026-02519-2

[research-repo]: https://github.com/isingmodel/generative-art-feature-study
