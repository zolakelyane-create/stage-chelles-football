# Journal des prompts – TP site vitrine (M2 STAPS)

**Projet :** Stage de l'AS Chelles Football (stage de 5 jours, 11-14 ans, Pâques 2027). Projet **fictif**.
**LLM utilisé pour tout le TP :** Claude (Anthropic), modèle Sonnet 5.5.

> Brouillon pré-rempli à partir de la conversation. Les passages marqués **[À COMPLÉTER]** sont à rédiger avec tes propres mots : le TP évalue ton esprit critique.

---

## Étape 1 – Compréhension du sujet et choix du thème

**Prompt 1.** « Voici le devoir que j'ai à réaliser. Guide-moi étape par étape… » (avec le lien du sujet)
*Analyse :* le LLM n'a pas pu lire le lien Google Docs. Il l'a signalé au lieu d'inventer le contenu et m'a demandé de coller le texte. Une fois le PDF fourni, il a résumé le TP et proposé un plan en 9 étapes. **[J'ai demandé à rallonger les étapes du plan de sorte à ce qu'il soit plus détaillé]**

**Prompt 2.** « Stage de 5 jours pour les 11-14 ans à Chelles. »
*Analyse :* le LLM a validé le choix et fait remarquer que le parent décide et paie, alors que le jeune joue : d'où un persona principal (parent) et un secondaire (jeune). **[Je valide ce choix car en tant que responsable légal, le parent est décisionnaire pour l'enfant]**

## Étape 2 – Fiche d'identité du stage

**Prompt 3.** Réponse à la fiche : nom, période (Pâques 2027 zone C, première semaine, 10h-17h), lieu, encadrement, 50 places, 135 € repas inclus, contact.
*Analyse :* le LLM a cherché les dates officielles : vacances de zone C du 3 au 19 avril 2027, donc stage du 5 au 9 avril. Il a inventé le contenu de la journée type (que j'avais laissé « à inventer »). Il a signalé que l'encadrement et la réglementation sur l'accueil de mineurs devaient être vérifiés. **[J'ai ajusté les horaires de la journée type]**

## Étape 3 – Stratégie marketing (page Informations)

**Prompt 4.** « Tout est très bien. On enchaîne. »
*Analyse :* le LLM a produit leads, pipeline et 8 KPI, avec des taux de passage présentés comme hypothèses et des chiffres cohérents entre eux (80 leads, 50 inscrits, 62,5 %). **[À COMPLÉTER : taux que je ne saurai juger. Peut-être un peu présomptueux par rapport au niveaud 'attractivité réel du club']**

**Prompt 5.** « Je ne corrige rien. Pas de budget de publicité payante. »
*Analyse :* le LLM a retiré le coût par lead des KPI et rédigé l'acquisition gratuite, les mots-clés SEO, le calendrier éditorial, le RGPD et les risques. Il a dit ne pas avoir trouvé de concurrents précis à Chelles et m'a demandé d'en repérer moi-même.

**Prompt 6.** « 3 concurrents locaux : US Vaires (250 €), FC Montfermeil, FC Thorigny (90 €). Estime-moi les coûts d'organisation. »
*Analyse :* le LLM a estimé les coûts à 5 225 € et un seuil de rentabilité de 36 inscrits, en précisant que ce sont des hypothèses. **

## Étape 4 – Google Forms

**Prompt 7.** « Pour l'étape 5, où dans les paramètres ? » et « Étape 6, j'appuie sur Envoyer ou Publier ? »
*Analyse :* le LLM ne voit pas mon écran : il a donné les chemins probables en précisant que les menus de Google changent. J'ai créé le formulaire de 11 questions. **[J'ai testé les liens en navigation privé pour m'assurer qu'ils étaient fonctionnels]**

## Étape 5 – Code du site

**Prompt 8.** « Passons à l'étape suivante » puis « Vas-y » (page Informations) et « On enchaîne avec le stage ».
*Analyse :* le LLM a généré le dossier du site (index, formulaire, informations, le stage, l'équipe, tarifs et FAQ, `css/style.css`), avec un menu identique partout, une feuille de style unique et un affichage adapté aux smartphones. ** 

---

## Sources des images

| Image | Source | Licence |
|---|---|---|
| `images/accueil-terrain.svg` | Illustration d'un terrain de football générée par Claude (SVG), créée pour ce site | Libre d'usage, créée pour ce projet |

**

## Ce que j'ai vérifié moi-même

- Dates des vacances de Pâques 2027 (zone C) : vérifiées par recherche web, du 3 au 19 avril 2027.
- Concurrents (US Vaires, FC Montfermeil, FC Thorigny) : fournis par moi.
- Coûts d'organisation et taux du pipeline : **hypothèses de travail** proposées par le LLM.
- **
