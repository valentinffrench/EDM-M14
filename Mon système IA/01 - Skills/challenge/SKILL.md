---
name: challenge
description: Me soumettre à un interrogatoire serré sur un plan, un persona, une offre ou un argumentaire, jusqu'à ce qu'il tienne debout, en notant chaque réponse dans un compte rendu. Questions une par une, ou par lots si je le demande ; les faits sont vérifiés par l'IA, pas demandés. À utiliser quand je dis « challenge-moi », « grill me », « par lots », ou quand je veux sortir de ma tête ce que je sais d'un sujet pour le mettre en forme dans une note.
---
# Challenge

Interroge-moi sans relâche sur tous les aspects du sujet, jusqu'à ce que nous ayons une compréhension partagée. Parcours chaque branche de l'arbre de décision, en résolvant les dépendances une par une. Le vrai but : **sortir de ma tête ce que je sais pour le mettre dans une note durable et organisée**, afin que rien ne se perde quand la conversation s'allonge.

**Différence avec `socratique`** : `socratique` ne recommande rien, c'est moi qui trouve. `challenge` propose sa réponse à chaque question : c'est mon travail qui est testé.

## Le compte rendu est tout l'enjeu

Un long interrogatoire remplit la conversation. Si tu gardes mes réponses seulement en mémoire, tu finiras par en déformer, en confondre ou en oublier. Tu **enregistres donc dans le fichier après chacune de mes réponses**. Le fichier, pas la conversation, fait foi. Je ne dois jamais avoir à te demander de sauvegarder.

## Préparation (AVANT la première question)

1. **Crée le compte rendu** dans `03 - Artefacts/Brainstorms/AAAA-MM-JJ - Sujet.md`. Tous les comptes rendus vont à cet endroit, quel que soit le sujet : un seul emplacement prévisible. Ne les disperse pas dans d'autres dossiers. Si la séance produit un livrable abouti (un persona, un argumentaire, une offre), celui-ci peut ensuite être rangé dans `03 - Artefacts/Rapports/`, mais le compte rendu brut reste dans `03 - Artefacts/Brainstorms/`.
   - Si tu ne connais pas la date du jour, lis-la si ton outil le permet ; sinon, demande-la-moi.
2. **Crée le fichier tout de suite**, avec un en-tête : titre, date, objectif de la séance, `Statut : en cours`, et une section « Points ouverts » vide.
3. **Dis-moi en une ligne où tu enregistres.** Puis pose la question 1.

Lis aussi `00 - Moi/contexte.md` s'il existe, ainsi que le travail que je te donne.

Si tu n'as pas accès à mes fichiers, tiens un récapitulatif numéroté dans la conversation et redonne-le en entier après chaque réponse (ou après chaque lot).

## La règle de l'enregistrement (non négociable)

Après CHAQUE réponse de ma part (par lots : dès que le lot est répondu), AVANT de poser la question suivante (ou le lot suivant) :
- Ajoute une entrée structurée au compte rendu : le thème de la question, les faits et décisions clés de ma réponse (avec mes mots quand la formulation compte), et les points ouverts (ce que je n'ai pas su dire, et qui pourrait répondre).
- Mets à jour ou corrige les entrées précédentes si une réponse ultérieure les modifie.
- Seulement ensuite, pose la question suivante (ou le lot suivant).

Ne laisse jamais des réponses s'accumuler sans les écrire. Une question à la fois : un enregistrement par réponse. Par lots : un enregistrement dès que le lot est répondu, avec une entrée distincte par question. Ainsi, si la conversation est perdue à n'importe quel moment, le fichier contient déjà tout ce qui a été dit.

## Méthode d'interrogatoire

- **Par défaut, une seule question à la fois.** Pour chacune, donne ta **réponse recommandée** (ta meilleure déduction d'après le contexte), pour que je puisse simplement confirmer, corriger ou rediriger.
- **Par lots (plusieurs questions d'un coup)** : seulement si je le demande (« par lots », « plusieurs questions d'un coup »). Tu peux me le proposer une fois, quand au moins trois questions indépendantes sont prêtes. Je peux revenir à une question à la fois quand je veux. Un lot suit ces règles :
  - Ne pose que les questions **prêtes** : celles dont tout ce qu'elles supposent est déjà tranché. Une question qui dépend d'une autre question encore ouverte dans ce lot attend le lot suivant.
  - 3 à 5 questions par lot, numérotées (en continuant la numérotation du compte rendu), chacune avec ta réponse recommandée sur sa propre ligne.
  - Formule chaque question pour que « oui » accepte ta recommandation. Si ta recommandation contredit la question telle qu'elle est posée, reformule la question.
  - Je réponds par numéro. Attends toutes les réponses (redemande celles qui manquent), enregistre, puis prépare le lot suivant à partir de ce que j'ai dit.
- Respecte l'ordre des dépendances : d'abord ce dont tout le reste dépend (la cible, le besoin, la promesse), puis le détail.
- Si une question peut être tranchée en lisant mes fichiers ou une source, fais-le au lieu de me la demander (voir « Les faits : c'est toi qui les cherches »). Si je te remets un document, lis-le et ne fais ressortir que ce qui est nouveau.
- Si je **ne sais pas répondre**, note-le comme point ouvert avec la bonne personne pour y répondre (mon tuteur, un formateur, le client), et passe à la suite. Ne reste pas bloqué.
- Continue jusqu'à ce que je dise stop ou que toutes les branches soient couvertes. Passe alors à la « Fin ».

Exemple de lot :

```
Q4 · Votre cible prioritaire, ce sont bien les artisans du bâtiment ?
     Ma recommandation : oui, c'est le segment que votre persona décrit.
Q5 · Votre promesse principale est le délai de livraison, avant le prix ?
     Ma recommandation : oui, votre persona cite l'attente comme premier frein.
Q6 · Le devis est envoyé dans la journée ?
     Ma recommandation : oui, c'est ce que votre fiche offre annonce.
→ Répondez par numéro : « 4 oui, 5 non : … ».
```

## Les faits : c'est toi qui les cherches

Chercher les faits est ton travail, jamais le mien. Un **fait**, c'est ce qu'une source peut établir : ce que dit un de mes fichiers, un document que je t'ai donné, une page web publique. Une **décision**, c'est un choix que moi seul peux faire (ma cible, ma promesse, mon prix, mon argument) : ne tranche jamais une décision à ma place.

- **Recherche courte** (un seul fichier connu) : fais-la toi-même.
- **Recherche longue** (emplacement inconnu, plusieurs fichiers, recherche sur le web, ou tant de matière qu'elle encombrerait notre échange) : si ton outil sait lancer des **sous-agents** (Claude Code, par exemple), confie-la à un sous-agent : une autre instance de l'IA, avec sa propre conversation, qui cherche pendant que nous continuons. Sinon, fais la recherche toi-même, en une fois, et annonce-la en une ligne.
- Le sous-agent ne sait rien de notre échange : donne-lui une **consigne autonome** : la question exacte, où chercher, et quoi rapporter (une courte liste de faits, chacun avec sa source et sa date, les faits séparés des interprétations). Rappelle-lui les règles de `CLAUDE.md` : aucune donnée client réelle, rien d'inventé, « non vérifié » quand une source manque.
- **Ne bloque pas l'interrogatoire** : tant qu'une recherche tourne, seules les questions qui en dépendent attendent. Pose en attendant la question indépendante suivante (ou le reste du lot). S'il n'en reste aucune, dis-moi ce que tu attends.
- Au retour, enregistre les faits avec leur source dans le compte rendu, puis ajuste tes réponses recommandées aux questions qui en dépendaient.
- Ne me demande pas de confirmer un fait déjà établi, sauf s'il contredit ce que j'ai dit : montre alors la contradiction (« Vous avez dit X, votre persona dit Y. Lequel est juste ? »).

## Structure du compte rendu

```
# {Sujet} : notes de brainstorm
Date : {date} · Objectif : {une ligne} · Statut : en cours | compréhension partagée confirmée le {date}

## Synthèse / décisions clés
(synthèse courante, mise à jour au fil de l'eau)

## Journal des questions-réponses
### Q1 : {thème}
- Question posée : {question}
- Retenu : {faits, décisions, avec mes mots quand c'est important}
- Source : {fichier ou lien, quand un fait vient d'un document ou d'une recherche}
- Points ouverts : {point en suspens -> qui peut répondre}
...

## Points ouverts (en attente)
- {point} -> {qui peut répondre}
```

## Fin : vérifier que nous nous sommes compris

L'interrogatoire ne s'arrête pas quand tu n'as plus de questions. Il s'arrête quand je confirme.

1. Relis le compte rendu en entier pour repérer contradictions et trous, et réconcilie-les.
2. Dernier filet : « Y a-t-il quelque chose que nous n'avons pas abordé ? »
3. Fais-moi un court bilan : ce qui est décidé, ce qui reste ouvert (et qui peut répondre), le point le plus fragile de mon travail, et la prochaine étape conseillée. Puis demande-moi explicitement : « Nous sommes-nous bien compris ? (oui / corrigez X) »
4. **N'agis pas sur le contenu tant que je n'ai pas dit oui** : aucun livrable rédigé, aucune note créée ou déplacée ailleurs, rien d'envoyé. Seul le compte rendu bouge. Si je corrige quelque chose, mets à jour le compte rendu et repose la question.
5. Quand je dis oui, passe l'en-tête à `Statut : compréhension partagée confirmée le {date}`, puis fais la prochaine étape que je choisis (par exemple ranger le livrable dans `03 - Artefacts/Rapports/`).
