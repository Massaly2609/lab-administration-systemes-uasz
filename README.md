# Lab Administration Systèmes (M1 GL & RS, UASZ)

Guide personnel, pas à pas, des TP du cours d'Administration Systèmes :

| TP | Sujet | Machines |
|---|---|---|
| TP 1 | Prise en main d'Ubuntu | VM `Ubuntu-Server-TP` |
| TP 2 | Explorer l'architecture Linux | VM `Ubuntu-Server-TP` |
| TP 3 | Installer et configurer un serveur Ubuntu | VM `srv-tp` |
| TP 4 | Utilisateurs, groupes et droits | VM `srv-tp` |
| TP 5 | Processus, services, planification et réseau | VM `srv-tp` |
| TP 6 | Sécuriser et sauvegarder un serveur | VM `srv-tp` |
| TP 7 | Virtualisation, conteneurs et supervision | VM `srv-tp` et son clone `srv-tp2` |
| TP Windows | Active Directory sous Windows Server | `DC01`, `PC-ETU01`, `DC02` (réseau interne `TP-AD`) |

Même architecture et même design que le Codelab Spring Boot UASZ : accueil façon page de cours,
une étape à la fois (barre latérale numérotée, boutons **Retour** / **Suivant**, flèches du clavier),
thème clair / sombre, schémas dessinés à la main.

Chaque étape donne : **le but** en une phrase, **comprendre**, **à faire** (pour Windows : onglets
**Dans l'interface** / **En PowerShell**), la **question du TP** avec sa réponse cachée, les encadrés
**Attention** et **Réflexe d'ingénieur**, puis le **point de contrôle** jaune.
Cliquer sur **Suivant** marque l'étape comme faite ; la progression reste dans le navigateur.

Les TP 3 à 7 finissent par l'étape **Refaire sans guide** : les commandes et les réponses sont cachées,
on répond d'abord, puis on clique pour comparer.

## L'ouvrir

- **En ligne** : https://massaly2609.github.io/lab-administration-systemes-uasz/ (GitHub Pages, ouvert à tous).
- **Sur son PC** : double-cliquer sur `index.html`. Il marche hors ligne ; seules les polices viennent d'Internet.
- Ou, pour l'avoir sur `http://localhost:8766` :

  ```powershell
  python -m http.server 8766
  ```

## Plan de nommage du lab Windows

| Élément | Valeur |
|---|---|
| Forêt / domaine racine | `lab.uasz.sn` (NetBIOS `UASZLAB`) |
| Domaine enfant | `scolarite.lab.uasz.sn` (NetBIOS `SCOLARITE`) |
| DC01 | `192.168.1.10` |
| DC02 | `192.168.1.20` |
| PC-ETU01 | `192.168.1.100` |
| Réseau | VirtualBox, réseau interne `TP-AD`, 192.168.1.0/24 |

Pourquoi `lab.uasz.sn` : Microsoft recommande un sous-domaine d'un domaine public de l'organisation.
On évite `.local` (mDNS), `.lan` (non réservé) et `uasz.sn` seul (DNS coupé en deux).
Alternative sans emprunter le nom de l'université : `uasz.internal`.

## Ajouter un TP

Tout le contenu est dans le tableau `TPS` du script de `index.html`. Un TP est un objet
`{id, code, titre, hand, lede, duree, env, statut, goals, steps}`, avec au besoin `fig` et `figT` (schéma
de sa page) et `aside` (carte à droite). Une étape est un objet
`{t, min, q, on, but, why, todo, cmds, ps, tbl, txt, diagram, see, ask, askL, ans, warn, pro, drill, quiz}` ;
`{part}` ouvre une nouvelle partie. Adresses : `#tp1`, `#tp1-etape-3`, `#ws-etape-12`…
Le rôle de chaque champ est expliqué dans le commentaire placé au-dessus de `TPS`.
Pour un nouveau TP : ajouter l'objet et un lien dans `<nav class="tnav">`.
Ne pas changer l'id d'un TP ni l'ordre de ses étapes : la progression enregistrée s'en sert.

## Mettre à jour le site en ligne

Dans un terminal ouvert dans ce dossier :

```powershell
git add .
git commit -m "Ce qui a changé"
git push
```

Le site en ligne se met à jour tout seul, une à deux minutes plus tard.
Le fichier vide `.nojekyll` dit à GitHub de servir les fichiers tels quels.

Guide personnel d'étude, non officiel.
