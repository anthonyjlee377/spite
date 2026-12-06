
# SPITE 0.1.2
### Scattering Parameter Inspection Tool for Engineers

*"The secret ingredient is SPITE :D"*

---

## 1. Introduction

SPITE is a lightweight single-file Python library for RF network analysis, 
built so undergraduate students can learn the basics of RF/microwave engineering and run simulations 
outside of class or internships without needing expensive, license-gated software.

SPITE is built around the `Network` class, which represents RF networks using 
frequency data, scattering parameters, reference impedance, and schematic information. 
Python operators are used for 1-port and 2-port network composition:
`@` for cascading and `**` for repeating networks.


## 2. Features

- The entire library is in one file
- Conversion between S, Z, Y, and ABCD parameters in both directions
- Lumped R, L, C and transmission line elements (2-port and 1-port)
- Schematics for 2-port and 1-port networks
- `@` for cascading 2-port and 1-port networks
- `**` for repeating a 2-port network 
- Linear, dB, phase, group delay, and Smith chart plots
- Time-domain gating
- Touchstone file import and export
- Very important functions such as `esqueleto()` and `merendola()` (for reasons beyond RF engineering)

## 3. Limitations

Features not yet implemented

- Frequency dependent / complex reference impedance
- General N-port topology / circuit connection
- Components such as waveguides, microstrips, etc.
- Noise factor as a network parameter / property

Try using [scikit-rf](https://scikit-rf.org/) for more advanced RF engineering.

## 4. Installation

SPITE depends on NumPy and Matplotlib. Nothing else.

```bash
pip install spite
```

In a notebook environment, run the following cell to install SPITE:

```bash
!pip install spite -q  # -q is optional
```

Then start your Python script or notebook with: 

```python 
import numpy as np
import spite as sp
```
SPITE imports Matplotlib internally. So importing Matplotlib again is 
unnecessary unless you want to make custom plots.

## 5. Examples

### Quarter-wave matching network

```python
f = np.linspace(0.1, 4e9, 100)  # frequency sweep

# Zc = sqrt(Z0*R) is the quarter-wave matching condition
matching_network = (
    sp.net2p_tline_series(f=f, f0=1e9, EL_deg=90, Zc=np.sqrt(50 * 75))
    @ sp.net1p_R(f=f, R=75)  # terminates the network with a 75-ohm load
)

matching_network.plot_schematic()  # horizontal stack of SYM2P_TLINE_SERIES + SYM1P_R
matching_network.plot_lin()  # S11 in linear scale with a color gradient to encode frequency
```

A quarter-wave transformer of `Zc = sqrt(Z0 * R_L)` matches a 75Ω load to a 50Ω
system exactly at `f0`.
| Schematic | Magnitude Response (linear) |
|:---:|:---:|
|![](images/matching_network_schematic.png) | ![](images/matching_network_mag.png) |


### Lumped-element low-pass filter

```python
f = np.linspace(0.1, 4e9, 100)  # frequency sweep

filter = (
    sp.net2p_L_series(f, 3.9785e-9)
    @ sp.net2p_C_shunt(f, 3.184e-12)
    @ sp.net2p_L_series(f, 3.9785e-9)
)

S11_at_2GHz = filter.sample(2e9, param="S", port_indices=(1, 1))
print(20 * np.log10(np.abs(S11_at_2GHz)))  # -3.0127 dB
filter.plot_schematic()
filter.plot_dB(floor=-30, port_indices=[(1, 1), (2, 1)])  # S11 and S21 in dB scale
```

| Schematic | Magnitude Response (dB) |
|:---:|:---:|
|![](images/lpf_schematic.png) | ![](images/lpf_mag.png) |


### Heart drawn on a Smith chart

```python
f = np.linspace(0.1, 4e9, 100) # Arbitrary frequency axis for plotting

theta = np.linspace(-0.5*np.pi, 1.5*np.pi, 100)
angular_diff = ((theta - 1.5*np.pi + np.pi) % (2*np.pi)) - np.pi
r = (1 - np.sin(theta) + 0.5*np.exp(-5*np.abs(angular_diff)))*0.4  # I came up with this heart shape :)

S11 = r*np.cos(theta) + 1j*r*np.sin(theta) + 0.4j
S = S11.reshape(-1, 1, 1)  # (Nf, N, N)

S = sp.check(S)   # This function checks if S is in the right format
f, S = sp.check_network(f, S) # f and S can now be used as network parameters
logo = sp.Network(f, S) # Z0 = 50 by default

ax = logo.plot_smith()
ax.set_title("")
ax.text(0.5, 1.12, "Scattering Parameter Inspection Tool for Engineers",
        transform=ax.transAxes, ha='center', fontsize=13, fontweight='bold')
ax.text(0.5, 1.05, "The secret ingredient is SPITE :D",
        transform=ax.transAxes, ha='center', fontsize=12, fontstyle='normal')
```
![](images/logo.png)


## 6. License and Citation

SPITE is released under the [0BSD License](https://opensource.org/license/0bsd).
The 0BSD license was deliberately chosen to encourage users to use SPITE for their own projects and to copy, modify, and reuse individual functions directly from the source code.

- You can use, modify, and share SPITE freely.
- Attribution is appreciated but not required.
- The software comes as is, with no warranty.

A bibtex is provided below for those who would like to cite SPITE:

```bibtex
@misc{spite,
  author       = {Lee, Anthony Jeongseok},
  title = {{SPITE: Scattering Parameter Inspection Tool for Engineers}},
  year         = {2026},
  howpublished = {\url{https://github.com/anthonyjlee377/spite}},
  note         = {Version 0.1.2}
}
```
And a text version for people who don't use LaTeX (yet):

```text
[1] A. J. Lee, “SPITE: Scattering Parameter Inspection Tool for Engineers,” ver. 0.1.2, 2026. [Online]. Available: https://github.com/anthonyjlee377/spite
```

## 7. Disclosure

- SPITE is an independent project unaffiliated with any supervisor or institution.
- Large language models have been used in the development of its source code and initial documentation. The source code is subject to human review and validation. The single-file source code is intended to serve as learning material for students in future versions, and therefore requires a balance between computational efficiency and pedagogical clarity to reflect this goal.
- I had fun.

