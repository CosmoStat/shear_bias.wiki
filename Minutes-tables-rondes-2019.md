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
  facilement. Sur la VM EDE19:
  ```bash
  git clone https://github.com/martinkilbinger/shear_bias.git
  cd shear_bias
  git checkout pure_python
  python3.6 setup.py install --user
  ```

  Il faut s'assurer que la librairie `shear_bias` est trouvée par python/ipython/jupyter, par example
  en rajoutant le `PYTHONPATH` dans `~/.bashrc`. 

  Si `galsim' n'est pas disponible, il faut l'installer:
  ```bash
  pip install galsim --user
  ```