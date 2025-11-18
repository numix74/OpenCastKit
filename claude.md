# OpenCastKit : une solution open-source de prévisions météorologiques mondiales haute résolution basées sur les données

[简体中文](README.md) | [English](README_en.md) | Français

Ce projet est une bibliothèque d'outils de modèles de prévisions météorologiques IA globales, reproduite, optimisée et open-source par l'équipe High-Flyer AI. Basé sur les articles de recherche [FourCastNet](https://arxiv.org/abs/2202.11214) et [GraphCast](https://arxiv.org/abs/2212.12794), nous avons construit un nouveau projet de prévisions météorologiques IA mondiales — **OpenCastKit** — qui peut être directement comparé au système traditionnel de modèles physiques du Centre européen pour les prévisions météorologiques à moyen terme (ECMWF) — le système intégré de prévision haute résolution (IFS).

Les paramètres du modèle entraîné sur les données ERA5 de janvier 1979 à décembre 2022 sont disponibles en open-source sur le [dépôt Hugging Face](https://huggingface.co/hf-ai/OpenCastKit). Nous avons également mis en ligne [HF-Earth](https://www.high-flyer.cn/hf-earth/), une démonstration mise à jour quotidiennement qui présente les résultats de prévision du modèle.

Voici quelques exemples de prévisions :

![Comparaison de trajectoire de typhon avec la trajectoire réelle](./img/wind_small.gif)

![Comparaison de la concentration de vapeur d'eau avec la situation réelle](./img/precipitation_small.gif)


## Dépendances

- [hfai](https://doc.hfai.high-flyer.cn/index.html) >= 7.9.5
- torch >= 1.8


## Entraînement

Les données brutes proviennent du jeu de données public [ERA5](https://www.ecmwf.int/en/forecasts/datasets/reanalysis-datasets/era5) fourni par le Centre européen pour les prévisions météorologiques à moyen terme (ECMWF). Il est nécessaire d'extraire les caractéristiques des données via le script `data_factory/convert_ear5_hourly.py` et de les convertir au format d'échantillons haute performance [FFRecord](https://www.high-flyer.cn/blog/ffrecord/).


### Entraînement de FourCastNet

Exécution locale :
```shell
python train_fourcastnet.py --pretrain-epochs 100 --fintune-epochs 40 --batch-size 4
```

Il est également possible de soumettre la tâche au cluster Yinghuo de High-Flyer, en utilisant 96 cartes A100 pour un entraînement parallèle de données :
```shell
hfai python train_fourcastnet.py --pretrain-epochs 100 --fintune-epochs 40 --batch-size 4 -- -n 12 --name train_fourcastnet
```

### Entraînement de GraphCast

Exécution locale :
```shell
python train_graphcast.py --epochs 200 --batch-size 2
```

Il est également possible de soumettre la tâche au cluster Yinghuo de High-Flyer, en utilisant 256 cartes A100 pour un entraînement parallèle en pipeline :
```shell
hfai python train_graphcast.py --epochs 200 --batch-size 2 -- -n 32 --name train_graphcast
```


## Structure du projet

- `train_fourcastnet.py` : Script d'entraînement pour le modèle FourCastNet
- `train_graphcast.py` : Script d'entraînement pour le modèle GraphCast
- `data_factory/` : Scripts de traitement et de conversion des données
- `img/` : Ressources d'images pour la documentation


## Références

```bibtex
@article{pathak2022fourcastnet,
  title={Fourcastnet: A global data-driven high-resolution weather model using adaptive fourier neural operators},
  author={Pathak, Jaideep and Subramanian, Shashank and Harrington, Peter and Raja, Sanjeev and Chattopadhyay, Ashesh and Mardani, Morteza and Kurth, Thorsten and Hall, David and Li, Zongyi and Azizzadenesheli, Kamyar and others},
  journal={arXiv preprint arXiv:2202.11214},
  year={2022}
}
```

```bibtex
@article{remi2022graphcast,
  title={GraphCast: Learning skillful medium-range global weather forecasting},
  author={Remi Lam, Alvaro Sanchez-Gonzalez, Matthew Willson, Peter Wirnsberger, Meire Fortunato, Alexander Pritzel, Suman Ravuri, Timo Ewalds, Ferran Alet, Zach Eaton-Rosen, Weihua Hu, Alexander Merose, Stephan Hoyer, George Holland, Jacklynn Stott, Oriol Vinyals, Shakir Mohamed, Peter Battaglia},
  journal={arXiv preprint arXiv:2212.12794},
  year={2022}
}
```


## Licence

Ce projet est open-source. Veuillez vous référer au fichier de licence pour plus de détails.


## Contribution

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir des issues ou à soumettre des pull requests.


## Contact

Pour plus d'informations, visitez [High-Flyer AI](https://www.high-flyer.cn/).
