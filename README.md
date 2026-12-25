<img src="assets/banner.svg" alt="Subhrojyoti Mandal: magnonics, micromagnetic simulation and open-source Python tools" width="100%">

I'm an Electrical & Electronic Engineering graduate from **KUET** in Khulna, Bangladesh. I simulate spin waves on the GPU, write the Python tools I need to analyse them, and send fixes to the micromagnetics software I use.

[mx3sw on GitHub](https://github.com/Dark-atoms/mumax3-spinwave-tools) · [mx3sw on PyPI](https://pypi.org/project/mx3sw/) · [Cite mx3sw](https://doi.org/10.5281/zenodo.24375849) · [LinkedIn](https://linkedin.com/in/subhrojyoti-mandal-20a285241)

## Featured: mx3sw

<a href="https://github.com/Dark-atoms/mumax3-spinwave-tools/blob/main/examples/tutorial.ipynb"><img src="https://raw.githubusercontent.com/Dark-atoms/mumax3-spinwave-tools/main/docs/images/dispersion.svg" alt="Spin-wave dispersion from a 2D FFT, following the exchange theory curve" width="420" align="right"></a>

[**mumax3-spinwave-tools**](https://github.com/Dark-atoms/mumax3-spinwave-tools) turns raw [MuMax3](https://mumax.github.io/) output into spin-wave results. Install it with `pip install mx3sw`.

- Reads `table.txt` and OVF files into pandas and NumPy
- Finds FMR peaks, even with uneven save times
- Maps the dispersion f(k) and compares it with theory
- Fits the Kittel formula to get Mₛ

It is tested, citable and open to pull requests. Four people from outside the project have already contributed.

<br clear="both">

## More projects

| Project | What it does | Built with |
|---|---|---|
| [**journal-line-profiler**](https://github.com/Dark-atoms/journal-line-profiler) | Click two points on an image and export the intensity profile as a publication-style plot or CSV | Python, Tk |
| [**dc-motor-pid-control**](https://github.com/Dark-atoms/dc-motor-pid-control) | Closed-loop motor drive: Hall-sensor RPM, 2 kHz H-bridge PWM with dead time, PID tuned over serial, and a washing machine controller built on it | Arduino, C++ |
| [**transformer-design**](https://github.com/Dark-atoms/transformer-design) | Designs a small transformer from its ratings: core size, laminations, turns, wire gauge and window fit | Python, Jupyter |
| [**ev-range-estimation**](https://github.com/Dark-atoms/ev-range-estimation) | Estimates electric car range in cold and mild weather from battery, speed, acceleration and weight, using 194 cars | MATLAB |
| [**waldo-location**](https://github.com/Dark-atoms/waldo-location) | Finds the shortest path through 68 places where Waldo was hiding, with proof, and a plan for searching a new book | Python, Jupyter |

## Upstream contributions

These pull requests are open and under review.

| Project | Change |
|---|---|
| [ubermag/oommfc #177](https://github.com/ubermag/oommfc/pull/177) | Keep the sign of negative, spatially varying parameters passed to OOMMF |
| [ubermag/mumax3c #103](https://github.com/ubermag/mumax3c/pull/103) | Support a different damping in each subregion |
| [ubermag/discretisedfield #552](https://github.com/ubermag/discretisedfield/pull/552) | Allow renaming point columns of line profiles that are not 3D |
| [ubermag/ubermag #195](https://github.com/ubermag/ubermag/pull/195) | Stop `debug_info()` crashing when mumax3 is installed |
| [ubermag/micromagneticmodel #105](https://github.com/ubermag/micromagneticmodel/pull/105) | Correct the magneto-elastic energy formula in the docs |
| [mumax/plus #214](https://github.com/mumax/plus/pull/214) | Cancel the stray field of the magnetic charges at the ends of a magnet, so that a short strip behaves like an infinitely long one |
| [mumax/plus #210](https://github.com/mumax/plus/pull/210) | Correct the sign of the DMI energy density in the docs |
| [K-Dense-AI/scientific-agent-skills #384](https://github.com/K-Dense-AI/scientific-agent-skills/pull/384) | Add a `mumax3` skill for setting up and analysing simulations |

I also answer questions on the [Ubermag help forum](https://github.com/ubermag/help/issues?q=commenter%3ADark-atoms).

## Research

I work on **spin-wave logic** (interferometric XOR/XNOR gates) and on **voltage-controlled magnetic anisotropy** as a low-power way to gate spin waves in CoFeB/MgO.

- VCMA-gated reconfigurable inline magnonic interferometer on a CoFeB/MgO waveguide. *Submitted to IEEE Transactions on Magnetics*
- Plasmon-enhanced thermal modulation of spin waves in YIG thin films (co-author). *Submitted to ACS Omega*
- Low-cost potentiometric pH sensor using pencil-graphite electrodes. *Submitted to ECCE*

**Tools I use:** Python, MuMax3, MATLAB/Simulink, C/C++, Arduino, Verilog/VHDL, LaTeX

Working on something similar? Open an issue on any of my repositories.
