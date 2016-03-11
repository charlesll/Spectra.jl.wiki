Welcome to the Spectra.jl wiki!

Copyright (c) 2016 Charles Le Losq 

Research Fellow at the Australian National University
email: charles.lelosq@anu.edu.au

Spectra.jl is under a MIT licence. see LICENCE.md for further details.

Spectra.jl is a package aimed at helping spectroscopic (Raman, Infrared, Nuclear Magnetic Resonance, XAS...) data treatment under Julia. It's aim is to provide the simplest way to perform actions like baseline fitting and removal or peak fitting for instance, while respecting the freedom offered by data treatment through coding. Therefore, Spectra.jl is aimed to be used explicitly with other packages like JuMP for building models. They key is to provide functions for simplifying the life of the spectroscopist, while still leaving him all the freedom that treating data with a performant computer language offers.

Spectra.jl is particularly focused on large datasets because of the high speed of Julia's, e.g. for performing peak fitting along Infrared diffusion profiles. For peak fitting for instance, the JuMP interface offers a very flexible yet clear way to build models, that can be solve with solvers such as Ipopt or NLopt.

Package is under construction, any help welcome!