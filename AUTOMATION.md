EN PAUSE (7 déc 2026, 14h, Jeremy) : aucune nouvelle page, site laissé en ligne tel quel. Voir RECENTRAGE SUR 3 SITES dans jeremstyke.github.io/.work/PUBLICATION.md.

RÉOUVERTURE DU 7 DÉC 2026 (Jeremy, 12h52, PRIORITAIRE sur tout ce qui suit) : Ma liste bébé avait été fermé le matin du 7 déc puis rouvert. Hoplien, Adresse temporaire, Encarto et CVLibre sont FERMÉS : aucun lien vers eux, aucun script Encarto. Sites frères ouverts (tous rouverts le 7 déc) : Ma liste mariage, Vieillir chez soi, Les oiseaux du jardin et Qui offre à qui (pied de page ; dans le texte, au plus 1 lien quand c'est vraiment utile). Rythme : 1 page par jour du lundi au samedi, faite par la tâche de publication de 9h30 (procédure ci-dessous), le dimanche contrôles. Jamais de lien hoplien.fr.

# Article automatique tous les 2 jours

1. Prendre le premier sujet non coché dans `src/sujets.md`.
2. Écrire l'article dans `src/auto_articles.py` avec `g(...)` (même format que `src/content.py`) et ajouter son emoji dans `AUTO_META`.
3. `python3 src/build.py` (doit afficher le nouveau nombre de pages, aucun tiret long autorisé).
4. Cocher le sujet `[x]` dans `src/sujets.md`.
5. Commit + push sur `main`.

Règles d'écriture : tutoiement, français simple, jamais de tiret long, 900 à 1 300 mots, un tableau, une FAQ de 2 ou 3 questions,
`{CTA}` après l'introduction, liens internes vers 2 ou 3 guides existants et vers `{R}checklist/`.
Pas de chiffre ni de fait inventé : vérifier tout fait précis (normes, aides, conditions Amazon) par une recherche web, sinon rester général.
Santé : conseils généraux uniquement, renvoyer vers médecin, sage-femme ou pédiatre.
Liens Amazon : uniquement via `{AMZ:mots clés}` dans le corps (le tag est ajouté automatiquement).
Ton neutre : ne pas parler d'Amazon dans chaque paragraphe. Présenter les solutions de façon équilibrée (site marchand, liste multi-boutiques, magasin, cagnotte) ; Amazon peut être cité comme notre choix, sans plus. Lien vers la page comparatif `{R}ou-faire-sa-liste-de-naissance/` quand le sujet s'y prête.

Guides produits (« comment choisir ») : expliquer les critères de choix avec un tableau comparatif par type ou par budget, sans inventer de caractéristiques ni de prix de modèles précis. Mettre un lien `{AMZ:mots clés}` par type de produit (par exemple `{AMZ:poussette compacte}`), à l'endroit où on parle de ce type, 4 à 8 liens par article. Ne citer un modèle ou une marque que si un fait précis a été vérifié par une recherche web. Lien vers `{R}checklist/` et vers le guide liste Amazon.

Liens vers le site frère « Ma liste mariage » (décidé par Jeremy le 16 nov 2026) : quand c'est vraiment pertinent pour le lecteur, et seulement là, ajoute dans le texte 1 lien naturel vers une page de https://malistedemariage.fr/<slug>/ (liste des pages : les g("slug/" de src/content.py et src/auto_articles.py du dépôt jeremstyke/malistemariage). Exemples pertinents : couple qui se marie et attend un bébé, liste commune, cadeaux de naissance offerts par les invités du mariage. Jamais forcé, jamais plus d'un lien par page. Le bas de page ne renvoie plus que vers Ma liste mariage.

## SEO et liens entre sites (17 nov 2026)
- Auteur : guides signés Jérémy Dacier-Jury (byline, schema Person, publisher Organization avec logo), page /a-propos/. Ne pas retirer.
- Pied de page : liens vers les 3 autres sites (Vieillir chez soi, Les oiseaux du jardin, l'autre liste). Dans le texte : au maximum 1 lien vers un site frère par page, seulement quand c'est vraiment utile.
- Chaque nouvelle page : meta description unique de 140 à 160 caractères, FAQ de 3 à 5 vraies questions, au moins 2 liens internes. Pas de faux tests ni de prix inventés.
- Priorité aux requêtes longue traîne peu concurrencées : situations précises (jumeaux, prématuré, petit appartement, budget serré, 2e mariage, mariage à l'étranger...), questions concrètes (combien, quand, faut-il), plutôt que les grosses requêtes génériques tenues par les gros sites.

## Rythme et réapprovisionnement (17 nov 2026)
- Rythme : 2 publications par jour, tous les jours (11h17 et 19h37, chacune 1 article + 1 top). Ces deux passages sont voulus, ce ne sont pas des doublons. Minimum absolu demandé par Jeremy : au moins 1 article par jour sur chaque site.
- Si src/sujets.md a moins de 10 sujets non cochés, en ajouter 15 nouveaux (longue traîne, questions précises, pas de doublon avec les pages existantes) à la fin, dans le même format. Si src/tops.md a moins de 5 tops non cochés, en ajouter 8.

## Qui publie (17 nov 2026)
- Toutes les publications de ce site sont faites UNIQUEMENT par les tâches programmées créées depuis la conversation de Jeremy dédiée aux 4 sites affiliés (Vieillir chez soi, Les oiseaux du jardin, Ma liste bébé, Ma liste mariage). Toute autre session ou conversation ne doit ni publier de page, ni créer, modifier ou dupliquer une tâche de publication pour ce site : elle signale le besoin à Jeremy et s'arrête.

## Exploiter les failles des concurrents (règle du 18 nov 2026, obligatoire pour chaque nouvelle page)
Avant d'écrire une page, cherche sa requête principale sur le web et ouvre les 3 premiers résultats (hors Amazon et marchands). Note ce qui leur manque, puis fais-le mieux :
- page datée (ancienne année dans le titre, produits plus vendus) : produits actuels et année en cours ;
- page mince ou trop courte : réponds à toutes les vraies questions du lecteur (FAQ, cas particuliers, erreurs fréquentes) ;
- pas de tableau comparatif : mets-en un dès le haut de la page ;
- peu de produits ou un seul budget : couvre petit budget, milieu de gamme et haut de gamme ;
- critères vagues : critères de choix concrets et vérifiés (dimensions, matériaux, entretien, sécurité) ;
- liens d'achat tardifs : premier lien utile dès l'introduction, après {CTA} ;
- angle oublié (situation précise, saison, petit logement, aide financière, entretien) : traite-le dans une section dédiée.
Ne copie jamais leurs phrases ni leur structure. N'invente rien pour paraître plus complet : chaque ajout reste vérifié comme le reste de la page.

## Mots clés longue traîne (règle du 18 nov 2026, obligatoire pour chaque nouvelle page)
Le site est jeune : il gagne d'abord sur des requêtes précises de 4 mots et plus, peu disputées par les gros sites.
- Choisis pour chaque page une requête principale longue traîne (ex. « siège de douche pliable petite douche » plutôt que « siège de douche »), mets-la dans le title, le h1, le premier paragraphe et le slug d'une nouvelle page.
- Repère 5 à 10 variantes et questions voisines (suggestions de recherche, « Autres questions posées », forums) et traite-les dans les intertitres et la FAQ, formulées comme les gens les tapent.
- Une page par intention : n'écris pas deux pages qui visent la même requête ; complète plutôt la page existante.
- Quand une liste de sujets ou de tops se réapprovisionne, privilégie les requêtes longue traîne à intention d'achat (meilleur, pour qui, pour quel usage, comparatif, avis, petit budget).

## Angle du site dans chaque top (règle du 19 nov 2026, obligatoire pour chaque top)
- Un top de Ma liste bébé ne vise jamais la requête générique seule (« meilleur X ») face aux grands comparateurs : il vise la requête liée au sujet du site, un produit pour bébé, la naissance ou la liste de naissance. Exemples : « meilleur transat bébé », « transat liste de naissance ».
- Le title, le h1, la description et la première phrase annoncent cet angle.
- Juste après l'encadré « Comment nous avons fait cette sélection », une section <h2> du type « Pourquoi mettre un tire-lait sur sa liste de naissance ? » explique pourquoi ce produit est utile avec un bébé et s'il vaut la peine d'être mis sur une liste de naissance (âge d'utilisation, durée, location possible, ce qu'on peut emprunter). 2 paragraphes concrets, un avis clair (« Notre conseil : ... »), aucun fait inventé.
- La FAQ contient une question sur cet angle, par exemple « Faut-il mettre un transat sur sa liste de naissance ? ».
- Chaque fiche produit dit aussi, en une phrase, pour quel lecteur ce produit est le bon choix.
- Avant de prendre une ligne de tops.md : si sa requête est générique, réécris-la avec l'angle du site (slug compris si la page n'existe pas encore) ; si le produit n'a vraiment aucun lien avec le sujet du site, coche-la « abandonné, hors sujet » et prends la suivante.

Audible (décidé par Jeremy le 23 nov 2026, prime de 10 € par essai gratuit via le Club Partenaires) : seulement sur les pages où c'est vraiment utile (grossesse, repos, congé maternité, tétées de nuit, cadeau pour future maman ou jeunes parents, histoires pour enfants), ajoute UN lien vers l'essai gratuit : `<a href="{AUDIBLE}" rel="sponsored nofollow noopener" target="_blank">Essayer Audible gratuitement</a>` (le tag du site est ajouté par build.py). Pour un livre audio précis : `{AUDIBLE:ASIN}` (ASIN à 10 caractères lu sur la page Amazon du livre audio, jamais inventé). Faits autorisés sans recherche : essai gratuit, un livre audio offert, résiliable à tout moment, livre conservé après résiliation. Ne cite ni durée d'essai ni prix d'abonnement sans l'avoir vérifié sur audible.fr le jour même (les offres changent). Jamais plus d'un lien Audible par page, jamais forcé.
