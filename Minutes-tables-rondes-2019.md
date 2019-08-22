# Projet `Weak-lensing shear bias`

## Tables Rondes, Euclid Banyuls 2019

### Minutes

### 1re réunion, 20/09/2019

Olivier, Marion, Antonello, Axel, Martin.

Fait:
* Martin a introduit le sujet à partir des slides de l'année dernière
  (Voir http://www.cosmostat.org/wp-content/uploads/2018/08/wl_tables_rondes.pdf)
  et le rapport de TR donné par Olivier l'année dernière
  (Voir).
* Tous: regarder le papier Pujol et al. 2019, les codes python et notebooks 
* Martin a créé une branche *pure_python* de `shear_bias` sans shapelens qu'on peut installer
  facilement. Sur la VM EDE19, le mieux est de le faire dans un environment `conda`.
  - D'abord, installer conda en
    le téléchargant depuis https://docs.conda.io/en/latest/miniconda.html.
    Activer conda, et la commande `python` va lancer celle de `conda`, version 3.7.

  - Puis, installer des autres packages avec conda (comme indiqué par Axel):
    ```bash
    conda install -c conda-forge galsim
    conda install yaml pyyaml
    conda install jupyter
    ```
  - Next, installer la librairie `shear_bias`:
    ```bash
    git clone https://github.com/martinkilbinger/shear_bias.git
    cd shear_bias
    git checkout pure_python
    python setup.py install --user
    ```

  Il faut s'assurer que la librairie `shear_bias` est trouvée par python/ipython/jupyter, par example
  en rajoutant le `PYTHONPATH` dans `~/.bashrc`. 

  Si `galsim` n'est pas disponible, il faut l'installer:
  ```bash
  pip install galsim --user
  ```