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
* Martin a créé une branche de `shear_bias` sans shapelens qu'on peut installer
  facilement. Sur la VM EDE19:
  ```bash
  git clone https://github.com/martinkilbinger/shear_bias.git
  cd shear_bias
  git checkout pure_python
  python3.6 setup.py install --user
  ```

  Pour que la librairie `shear_bias` soit être trouvée, rajouter dans `~/.bashrc`:
  ```bash
  export PYTHOPATH=$PYTHONPATH:$HOME/.local/lib/python2.7/site-packages
  . ~/.bashrc   # seulment la première fois après modification
  ```

  Si ne pas disponible, il faut installer `galsim`:
  ```bash
  pip install galsim --user
  ```