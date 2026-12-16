# TP 1 — Croissance bactérienne et température   
**Auteurs :** Zoubida Kenabsi — Master Microbiologie Appliquée, USTO-MB   
## Objectif 
Étudier l'effet de la température (30 °C / 37 °C) sur la croissance de E. coli, S. aureus et P. aeruginosa.  
## Données 
`data/raw/croissance.csv` : souche, temperature (°C), replicat, temps_h (h), DO600 (densité optique à 600 nm). 
## Reproduire l'analyse 
```
conda env create -f environment.yml
conda activate tp1
jupyter lab (ouvrir notebooks/analyse_croissance.ipynb)
``` 
## Licence 
Code : MIT — Données : CC-BY 4.0 

![Courbes de croissance](results/courbes_croissance.png)
