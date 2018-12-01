# Avant de passer en prod

1) S'assurer que tout marche  
2) Changer le numéro de version dans `menu.unity` -> **main camera** -> VERSION  
3) changer le numéro dans `map.unity` -> Canvas (1) -> Text -> ...  

<br>

4) push en local  

---

5) Mettre la version 64 bits de discord dans le dossier `Assets/discordRPC`  
6) Compiler pour windows 64  

<br>

7) Mettre la version 32 bits de discord dans le dossier `Assets/discordRPC`  
8) Compiler pour windows 32  

<br>

9) Remettre la version 64 bits de discord dans le dossier `Assets/discordRPC`  

---

10) Verifier que il n'y a pas de changement dans Git, et push en ligne  
11) Sur **Master** : modifier le fichier `VERSION.json` et commit en ligne  

<br>

12) Merge vx.x.x into master  
13) Vérifier le tout et commit en ligne  

---

14) Rédiger la release et upload  

<br>

15) ⚠️ Tester à plusieurs  

<br>

16) Modifier la page download dans le repo [`website`](https://github.com/OnTheCALL/website/blob/master/download/readme.md)  

<br>

17) Envoyer la MAJ sur discord  

<br>

18) ***Enjoy the game !***