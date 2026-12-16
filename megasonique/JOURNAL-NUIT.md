# Journal de nuit : Mégasonique (16 → 17 décembre)

Ta consigne : « Améliore le gameplay de base. N'hésite pas à trouver de nouvelles idées. Essaie plusieurs choses, teste, recommence. »

Comment j'ai travaillé, comme dans un studio :
1. Je pose une **hypothèse**, par exemple « le joueur s'ennuie entre deux actions ».
2. Je code la plus petite version qui permet de la vérifier.
3. Je la **teste** avec un joueur automatique (rythme, blocages) et sur des captures d'écran de téléphone.
4. Je **garde, je corrige ou je jette**.

Chaque étape est enregistrée à part dans Git (branche `megasonique`), donc on peut revenir en arrière.

👉 Jouer : https://claude.ai/artifact/KRyA8jxk4EcFJ3VdiczUji (v0.9)

---

## Le diagnostic de départ (v0.5)

1. **On attend trop.** Après 1 minute d'installation, on regarde l'acier monter pendant 4 minutes.
2. **On ne voit pas ce qui coince.** Mine pleine ? Fonderie à sec ? Il fallait lire des chiffres.
3. **Un seul objectif, puis la fin.**
4. **Rien ne pousse à s'étendre**, donc les croisements servaient peu.

---

## Ce que j'ai essayé

### 0. Les croisements (ta demande d'hier soir) ✅ gardé (v0.5)
- **Chaque croisement a un feu vert ou rouge.** Un train attend que l'autre soit passé.
- **Les trains ne s'arrêtent jamais sur un croisement**, donc ils ne peuvent pas se bloquer entre eux.
- **Les quais sont les bandes blanches au bout des voies**, là où le train stationne. On ne peut pas y croiser une autre voie. Si tu essaies, le tracé devient rouge et le jeu dit « sors du bâtiment par une autre case ».
- **Test :** 15 cartes remplies de voies au hasard. Jamais deux trains sur un croisement, aucun blocage.
- ⚠️ **À surveiller :** la règle des quais peut agacer quand on veut faire partir deux voies du même côté d'un bâtiment.

### A. Voir ce qui coince ✅ gardé
- **Un débit « +27/min »** sous l'acier et le charbon.
- **Des bulles au-dessus des bâtiments** : 📦 plein, ⚠️ manque ⚫, 🛤️ relie-moi, ⏳ s'épuise, 🪨 épuisée.
- **Toucher un bâtiment explique quoi faire.**
- **Pourquoi c'est important :** la boucle « je vois un problème → je le règle » est le cœur des jeux d'usine.

### B. Jalons avec choix de cartes ✅ gardé (v0.6)
- **Chaque livraison aux Ateliers remplit la barre dorée en haut.** Quand elle est pleine, le jeu se met en pause et tu choisis **1 amélioration parmi 3** : mines plus rapides, grand four, roues graissées, grue de quai, ridelles, entrepôts, rails d'occasion, ferraille, filon riche.
- **Mesure :** une carte toutes les 45 à 70 secondes. Il y a une récompense et un choix régulier, et chaque partie est un peu différente (moins linéaire).

### C. Gisements qui s'épuisent ✅ gardé (v0.7)
- **Les filons ont des réserves** : 240 près des Ateliers, 600 plus loin. Une alerte prévient à 25 %.
- **Des prospecteurs trouvent un nouveau gisement** si un type vient à manquer, donc on ne peut jamais être bloqué.
- **Mesure :** le premier filon s'épuise juste au moment de la locomotive à vapeur. C'est le signal pour s'étendre, et les croisements deviennent utiles.

### D. Deuxième époque : le diesel ✅ gardé (v0.7)
- **Après la vapeur, on trouve du pétrole.** On fore un puits (le chevalet de pompage bouge), on pose une **raffinerie** (2 🛢️ → 1 ⛽), et on vise la **locomotive diesel** (200 🔩 + 100 ⛽) : trains jaunes, encore plus rapides.
- **Corrigé en route :**
  - Objectif rééquilibré : 250 🔩 + 80 ⛽ au départ, mais l'acier freinait tout.
  - Astuce « pose une 2ᵉ fonderie ».

### E. Imprévus à toucher du doigt ✅ gardé (v0.8)
L'idée vient des incidents de Gare du Désert, que tu avais aimés. Toutes les 1 à 2 minutes :
- 🏜️ **Voie ensablée** : les trains s'arrêtent, touche 3 fois le sable.
- 🔧 **Train en panne** : touche-le.
- 🎁 **Caisse d'acier perdue** : touche-la, c'est un bonus.

Une bulle « 👆 » avec un compte à rebours s'affiche. Si tu ne fais rien, tout se règle seul : c'est juste plus lent. **Mesure :** un joueur réactif va environ 20 % plus vite.

### F. Chrono et records ✅ gardé (v0.9)
- **Ton temps est noté** à chaque locomotive, et ton meilleur temps est gardé.
- **Un écran de fin** propose « Rejouer (battre le record) ». C'est une raison de refaire une partie.

---

## Rythme mesuré (joueur automatique réactif, 6 cartes différentes)

| | Vapeur | Diesel |
|---|---|---|
| Avant (v0.5) | ~5 min | (n'existait pas) |
| Maintenant (v0.9) | 4 à 6 min | 10 à 13,5 min |

Le joueur automatique est un peu bête : une seule fonderie, il ne croise jamais exprès. Toi, tu devrais aller plus vite.

---

## Ce que j'aimerais que tu testes au réveil

1. **Les cartes** : est-ce agréable, trop souvent, pas assez ? Est-ce que la pause te gêne ?
2. **Les imprévus** : amusants ou énervants ? Trop fréquents ?
3. **La règle des quais** (pas de croisement près d'un bâtiment) : est-ce qu'elle t'a bloqué ?
4. **L'épuisement des mines** : stimulant ou stressant ?
5. **Le diesel** : est-ce que tu as envie de continuer après la vapeur ?

Dis-moi juste « garde / enlève / change » pour chaque point, ça suffit.

## Idées que je n'ai PAS faites (pour plus tard)

- **Époque électrique** ⚡ : caténaire et sous-stations. C'est ton métier, tu pourrais nous apprendre des choses réalistes à mettre dans le jeu.
- **Voies à plusieurs arrêts et aiguillages** : plus de profondeur, mais un gros chantier.
- **Les trains à vapeur consomment du charbon** : une contrainte d'entretien.
- **Commandes express** : « livre 30 ⚫ en 1 min → bonus ».

## Où sont les choses

- **Le jeu :** `megasonique/index.html`, une seule page.
- **L'historique :** les commits de la branche `megasonique` (v0.5 croisements → v0.9 chrono).
- **Les notes du projet :** `CLAUDE.md`.
- **Pas encore fait :** rien n'est en ligne sur le site public. Gare du Désert v0.6 attend toujours ton accord pour être mis en ligne.
