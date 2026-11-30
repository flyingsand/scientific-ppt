# Scientific PPT

[![English](https://img.shields.io/badge/English-blue?style=for-the-badge)](README.md)
[![简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-lightgrey?style=for-the-badge)](README.zh-CN.md)

`scientific-ppt` is a Codex skill for creating, revising, and reviewing scientific slides for oral presentations, including lab meetings, journal clubs, thesis defenses, and academic talks.

## Presentation design

- Build a story around the research question, key evidence, and intermediate conclusions. Put detailed explanations and transitions in speaker notes.
- Use a white background, blue takeaway titles and rules, and black body text by default. Let the title state the main point, supported by one main figure or a direct comparison, without a repeated summary at the bottom.
- Select the panels needed to support each slide's conclusion while preserving necessary controls, units, and experimental conditions.
- Use `Yuanti SC` for Chinese text, falling back to `Resource Han Rounded CN` when unavailable. Use `Comic Sans MS` for English slide text and `Times New Roman` for English text and numbers inside statistical charts.
- Keep slides static by default. When animation helps explain changes over time, spatial correspondence, or a mechanism, write an animation script first, implement native animations in PowerPoint, inspect each step in slide show mode, and deliver the script with the presentation. Creating native animations requires an accessible PowerPoint environment.

These defaults support oral delivery. Reports intended to be read independently do not automatically inherit the same short-text limits. Explicit user requirements and supplied templates take precedence.

## Installation and use

On macOS or Linux, clone the repository into your personal Codex skills directory:

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/flyingsand/scientific-ppt.git "$HOME/.agents/skills/scientific-ppt"
```

Invoke the skill in Codex with `$scientific-ppt`. Provide the audience, presentation length, and a paper or existing slide deck to help set the scope and pace. For example:

> $scientific-ppt Create a 12-minute lab meeting presentation based on this paper. The audience knows the field. Use the paper's key figures to explain the research question, method, and evidence, and write transitions in the speaker notes.

See the [official Codex skills documentation](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) for skill installation locations.

## Fonts

`Yuanti SC` remains the preferred Chinese font. If it is unavailable, use the Simplified Chinese static TTF fonts from the author's [Resource Han Rounded release](https://github.com/CyanoHao/Resource-Han-Rounded/releases/tag/v0.990). Use Regular for body text and, when useful for title readability, Medium for headings. The fonts use the SIL Open Font License; see the author's [license notice](https://github.com/CyanoHao/Resource-Han-Rounded/blob/master/LICENSE.md). This repository does not bundle fonts, and installing the skill does not install them automatically.

## Skill files and sources

- [SKILL.md](SKILL.md) contains the layout, content selection, narrative, and delivery instructions. The skill instructions and supporting references are currently in Chinese.
- [Figure editing examples](references/examples.md), [statistical chart styling](references/chart-style.md), and the [animation workflow](references/animation-workflow.md) provide practical references.
- This skill is independently compiled from Susan McConnell's public course. It is not an official release by the speaker or Stanford. Rights to lecture examples and their underlying materials remain with their respective authors or rights holders. Course and handout links are listed in [Sources](references/sources.md).
- The three statistical chart references are cropped from Figures 5, 6(b), and 9(b) of the VISTA paper by Qiushi Han, Keya Hu, Linlu Qiu, Cathy Wu, and Kaiming He. [Paper](https://arxiv.org/abs/2610.02200v1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
