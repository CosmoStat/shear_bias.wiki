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
  facilement. Sur la VM EDE19, le mieux est de le faire dans un environment `conda`. Ca marche
  avec python2.

  - D'abord, installer conda en
    le téléchargant depuis https://docs.conda.io/en/latest/miniconda.html.
    Activer conda, et la commande `python` va lancer celle de `conda`, version 3.7.

  - Puis, installer des autres packages avec conda (comme indiqué par Axel, avec les bonnes versions):
    ```bash
    conda install -c conda-forge galsim=2.1.4
    conda install yaml
    conda install pyyaml=3.12
    conda install matplotlib
    conda install jupyter
    ```
  - Next, installer la librairie `shear_bias`:
    ```bash
    git clone https://github.com/martinkilbinger/shear_bias.git
    cd shear_bias
    git checkout pure_python
    python setup.py install --prefix /home/ede2019/miniconda3
    ```

### 2me réunion, 22/09/2019

Olivier, Marion, Antonello, Axel, Martin.

Axel a réussi à installer shapelens (en stand-alone), et tourner le notebook sous la VM
(avec python2).
