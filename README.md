# Hi, I'm Subhrojyoti Mandal 👋

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Subhrojyoti%20Mandal-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/subhrojyoti-mandal-20a285241)
[![mx3sw DOI](https://img.shields.io/badge/mx3sw-10.5281%2Fzenodo.24375849-1682D4?logo=zenodo&logoColor=white)](https://doi.org/10.5281/zenodo.24375849)
[![Ubermag contributor](https://img.shields.io/badge/Ubermag-contributor-6A4C93)](https://github.com/ubermag)

Electrical & Electronic Engineering graduate from **KUET** (Khulna, Bangladesh) working on **magnonics and micromagnetic simulation**. I write open-source Python tools for spin-wave analysis, contribute fixes upstream to the micromagnetics ecosystem, and build low-cost sensors and embedded systems.

### Research interests

- **Magnonics & spin-wave logic**: interferometric XOR/XNOR gates, reconfigurable magnonic waveguides
- **Voltage-controlled magnetic anisotropy (VCMA)**: low-power gating of spin waves in CoFeB/MgO
- **Micromagnetic simulation**: GPU simulation with MuMax3, dispersion relations, FMR, Kittel fits

## 🔧 Open-source projects

| Repo | What it does |
|---|---|
| [**mumax3-spinwave-tools**](https://github.com/Dark-atoms/mumax3-spinwave-tools) (`mx3sw`) | Tested Python helpers for MuMax3 spin-wave analysis: OVF/table readers, FFT spectra, f(k) dispersion maps and plotting, Kittel fits. v0.4.0, [DOI 10.5281/zenodo.24375849](https://doi.org/10.5281/zenodo.24375849), with contributions from outside the project |
| [**journal-line-profiler**](https://github.com/Dark-atoms/journal-line-profiler) | Desktop tool: click two points on an image, get its intensity line profile as an Origin-style publication plot or CSV |
| [**dc-motor-pid-control**](https://github.com/Dark-atoms/dc-motor-pid-control) | Arduino DC motor drive: Hall-sensor RPM measurement, 2 kHz H-bridge PWM with dead time, and PID speed control tuned over serial |
| [**waldo-location**](https://github.com/Dark-atoms/waldo-location) | Genetic-algorithm search-path optimization over the 68 known Waldo locations in the first seven *Where's Waldo?* books |

## 🤝 Upstream contributions

**[Ubermag](https://github.com/ubermag)** micromagnetics framework (under review):

- [oommfc#177](https://github.com/ubermag/oommfc/pull/177): keep the sign of negative spatially varying parameters (e.g. easy-plane anisotropy) passed to OOMMF
- [mumax3c#103](https://github.com/ubermag/mumax3c/pull/103): support per-subregion damping in the MuMax3 calculator
- [discretisedfield#552](https://github.com/ubermag/discretisedfield/pull/552): allow renaming point columns of non-3D line profiles
- [micromagneticmodel#105](https://github.com/ubermag/micromagneticmodel/pull/105): fix the magneto-elastic energy formula in the docs
- [ubermag#195](https://github.com/ubermag/ubermag/pull/195): fix `ubermag.debug_info()` crashing when mumax3 is installed

**Other micromagnetic simulators:**

- [mumax/plus#210](https://github.com/mumax/plus/pull/210): fix the sign of the DMI energy density in the `DmiTensor` docs (under review)

**AI agent skills for science:**

- [scientific-agent-skills#384](https://github.com/K-Dense-AI/scientific-agent-skills/pull/384): new `mumax3` skill so AI agents can set up and analyse MuMax3 micromagnetic simulations (under review)

I also answer micromagnetics questions on the [Ubermag help forum](https://github.com/ubermag/help/issues?q=commenter%3ADark-atoms).

## 🔬 Research submissions

- VCMA-gated reconfigurable inline magnonic interferometer on a CoFeB/MgO waveguide (XOR/XNOR logic). *Submitted, IEEE Transactions on Magnetics*
- Plasmon-enhanced thermal modulation of spin waves in YIG thin films (co-author). *Submitted, ACS Omega*
- Low-cost potentiometric pH sensor using pencil-graphite electrodes. *Submitted, ECCE*

## 🛠 Tools

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![C/C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?logo=cplusplus&logoColor=white)
![MATLAB/Simulink](https://img.shields.io/badge/MATLAB%2FSimulink-E16737?logo=mathworks&logoColor=white)
![MuMax3](https://img.shields.io/badge/MuMax3-GPU%20micromagnetics-76B900?logo=nvidia&logoColor=white)
![Verilog/VHDL](https://img.shields.io/badge/Verilog%2FVHDL-555555)
![Arduino](https://img.shields.io/badge/Arduino-00878F?logo=arduino&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?logo=latex&logoColor=white)

## 🎓 Education

**B.Sc. in Electrical & Electronic Engineering**, Khulna University of Engineering & Technology (KUET), Khulna, Bangladesh

## 📫 Contact

[LinkedIn](https://linkedin.com/in/subhrojyoti-mandal-20a285241) · or open an issue on any of my repos
