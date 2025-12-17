# quantum-energy-levels
Python code to compute and print the first few energy levels of a particle in a 1D infinite potential well (particle in a box) with ħ = m = L = 1.”

#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Created on Sat Dec 14 11:07:29 2024
@author: benhammoudasalma
"""

import numpy as np

# using natural units: ħ = m = L = 1
hbar = 1  # Planck's constant over 2π
m = 1     # particle mass
L = 1.0   # length of the box
n_max = 5 # number of energy levels to calculate

# calculate and print energy levels
for n in range(1, n_max + 1):
    E_n = (n**2 * np.pi**2 * hbar**2) / (2 * m * L**2)
    # print energy rounded to 3 decimal places
    print(f"Energy level E_{n} = {E_n:.3f}")
