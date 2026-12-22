<div align="center">

<h1>WeaveMem: Scalable Streaming Memory with Interval Dynamics</h1>

<div>
    <a href="https://openreview.net/profile?id=~Duo_Xu7">Duo Xu</a><sup>1,2,*</sup>&emsp;
    <a href="https://openreview.net/profile?id=~Ziyu_Wei2">Ziyu Wei</a><sup>1,*</sup>&emsp;
    <a href="https://openreview.net/profile?id=~Ziqin_Wang2">Ziqin Wang</a><sup>1,2,&dagger;</sup>&emsp;
    <a href="https://openreview.net/profile?id=~Jie_Hu4">Jie Hu</a><sup>2</sup>&emsp;
    <a href="https://openreview.net/profile?id=~Jiahao_Xie2">Jiahao Xie</a><sup>1,&dagger;</sup>&emsp;
    <a href="https://openreview.net/profile?id=~Si_Liu5">Si Liu</a><sup>1</sup>
</div>
<div>
    <sup>1</sup>Colab, Beihang University&emsp;
    <sup>2</sup>Meituan
</div>
<div>
    <sub><sup>*</sup>Equal contribution&emsp;<sup>&dagger;</sup>Corresponding authors</sub>
</div>

<br/>

<div>
    <a href="https://arxiv.org/abs/2612.34096">
        <img src="https://img.shields.io/badge/arXiv-2612.34096-B31B1B.svg?logo=arxiv&logoColor=white" alt="arXiv 2612.34096">
    </a>
    <a href="https://arxiv.org/pdf/2612.34096">
        <img src="https://img.shields.io/badge/Paper-PDF-EC1C24.svg?logo=adobeacrobatreader&logoColor=white" alt="Paper PDF">
    </a>
    <a href="#release-plan">
        <img src="https://img.shields.io/badge/Code-Coming_Soon-F58220.svg?logo=github" alt="Code Coming Soon">
    </a>
    <a href="#release-plan">
        <img src="https://img.shields.io/badge/Checkpoints-Coming_Soon-FFD21E.svg?logo=huggingface&logoColor=black" alt="Checkpoints Coming Soon">
    </a>
    <a href="LICENSE">
        <img src="https://img.shields.io/badge/License-Apache_2.0-3B82F6.svg" alt="License">
    </a>
</div>

<br/>

<img src="assets/overview.png" width="100%" alt="WeaveMem Overview">

</div>

## Overview

Official repository for **[WeaveMem: Scalable Streaming Memory with Interval Dynamics](https://arxiv.org/abs/2612.34096)**. WeaveMem organizes streaming demonstration and execution histories into interleaved anchor–dynamics blocks (**DynEx**) and selects relevant blocks at inference via training-free context-guided readout (**DynSelect**) for long-horizon vision-language-action manipulation.

## Release Plan

- [x] Paper on arXiv ([arXiv:2612.34096](https://arxiv.org/abs/2612.34096))
- [ ] WeaveMem policy training & streaming inference code (*Coming Soon*)
- [ ] DynEx interval extractor & DynSelect evaluation suite (*Coming Soon*)
- [ ] Pretrained checkpoints on RoboMME (*Coming Soon*)

## Citation

If you find WeaveMem useful for your research, please consider citing:

```bibtex
@article{xu2026weavemem,
  title   = {WeaveMem: Scalable Streaming Memory with Interval Dynamics},
  author  = {Xu, Duo and Wei, Ziyu and Wang, Ziqin and Hu, Jie and Xie, Jiahao and Liu, Si},
  journal = {arXiv preprint arXiv:2612.34096},
  year    = {2026}
}
```

## License

This repository is released under the [Apache-2.0 License](LICENSE).
