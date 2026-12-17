# world_aquitard_systems

Code for the study "Irreversible collapse of the world's aquitard systems demands urgent policy action" by Masoud Rostami, Bijan Fallah, Iulii Didovets, Junxin Guo, Kasra Rafiezadeh Shahi, Zhaowu Yu, Huiwen Zhang, Chi-yuen Wang, Wanting Hou, Farahnaz Fazel-Rastgar and Li-Yun Fu.

A random-forest subsidence classifier and a one-dimensional Terzaghi consolidation model, forced by two global hydrological models and five climate models, that separate groundwater-storage change into recoverable and irrecoverable components.

`src/` holds the consolidation model, `scripts/` the analysis pipeline, and `data/` the model outputs.

Input data are not included; their sources are given in the manuscript Methods. Set `MR_GWASSER_DATA` to the input folder and `MR_GWASSER_OUT` to the output folder.

Install the dependencies in `environment.yml` and run the scripts in `scripts/` in the order described in the Methods.

Licence: MIT.
