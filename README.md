# CoMelSinger Demo Page

This repository contains the project demo page for **CoMelSinger: Discrete Token-Based Zero-Shot Singing Synthesis With Structured Melody Control and Guidance**.

The page presents the paper overview, methodology figures, objective and subjective results, and audio demos for both seen-singer and zero-shot singing voice synthesis settings.

## Contents

- `index.html` - the complete demo page, including styles and JavaScript.
- `CoMelSinger-overall.png` - the main system overview figure.
- `figures/` - figures used by the introduction, methodology, and result sections.
- `seen/` - audio samples for seen-singer demos.
- `unseen/` - audio samples for zero-shot demos grouped by singer.

## Local Preview

Run a local static server from this directory:

```bash
python3 -m http.server 8001
```

Then open:

```text
http://localhost:8001/
```

Any available port can be used if `8001` is already occupied.

## Asset Notes

The demo page uses relative paths, so the directory structure should be kept unchanged when deploying. The page is otherwise self-contained, except for external Google Fonts loaded in the HTML head.

Audio files are expected to follow these names:

- Seen-singer demos: `GT.wav`, `Reference.wav`, `maskgct.wav`, `vevo.wav`, `ours.wav`
- Zero-shot demos: `reference.wav`, `maskgct.wav`, `vevo.wav`, `ours.wav`

## Paper

- Paper: <https://arxiv.org/pdf/2509.19883>
- Abstract: <https://arxiv.org/abs/2509.19883>
- Homepage: <https://zhaojunchuan.github.io/>

## Citation

```bibtex
@article{zhao2026comelsinger,
  title={Comelsinger: Discrete token-based zero-shot singing synthesis with structured melody control and guidance},
  author={Zhao, Junchuan and Zeng, Wei and Lyu, Tianle and Wang, Ye},
  journal={IEEE Transactions on Audio, Speech and Language Processing},
  year={2026},
  publisher={IEEE}
}
```

## Contact

For questions about the demo page or paper, please contact Junchuan Zhao at `junchuan@comp.nus.edu.sg`.
