# Portfolio — Mohamed Dhia Ghorghar

Portfolio personnel responsive en HTML, CSS et JavaScript.

## Lancer le site
- Ouvrir `index.html` dans un navigateur.
- Garder `style.css`, `script.js`, `assets/portrait.jpg` et `CV_Mohamed_Dhia.pdf` dans les emplacements fournis.

## Mise en ligne GitHub Pages
Importer tout le contenu du dossier dans la racine du dépôt GitHub, puis activer GitHub Pages depuis `Settings > Pages` avec la branche `main` et le dossier `/ (root)`.

## Personnalisation
- Contenu : `index.html`
- Design : `style.css`
- Interactions : `script.js`

Le site utilise Google Fonts via connexion Internet. Le reste du site fonctionne sans dépendance JavaScript externe.

# Pré-Guichet - explication d'idéé
# PRÉ-GUICHET
## Prototype web — Vérification intelligente de dossiers administratifs

 Une connexion Internet est nécessaire pour charger React, Babel, Tailwind CSS et les polices depuis leurs CDN.

# vous trouvez le lien de ce site dans la section projets qui se trouve dans la barre en haut de mon portfolio qui va te mener jusqu'à "réalisation" où vous aurez l'accées  en cliquant sur ouvrir Pré-guichet 

•	### 1. Présentation
Pré-Guichet est un prototype web qui aide les usagers à préparer leurs dossiers administratifs avant dépôt au guichet. Il repère les pièces manquantes et anomalies, puis propose des corrections.

**Slogan :** « Ton dossier vérifié avant le guichet ».

> Pré-Guichet est une aide à la préparation. Ce n’est pas un conseil juridique et le service ne garantit pas l’acceptation d’une demande.

•	### 2. Objectifs
- Simplifier la préparation des démarches administratives.
- Vérifier les pièces selon la checklist du guichet choisi.
- Signaler les anomalies et expliquer comment les corriger.
- Faciliter la compréhension des courriers administratifs.
- Permettre un entraînement à l’entretien.
- Laisser la validation finale à l’usager.

•	### 3. Fonctionnalités
1. **Accueil** — présentation du service et lancement de la démo.
2. **Choix de démarche** — sélection d’une formalité et d’un guichet, avec checklist fictive.
3. **Téléversement** — ajout de documents par sélection, glisser-déposer ou prise de photo.
4. **Analyse simulée** — quatre agents :
   - Agent lecteur : extraction fictive des informations.
   - Agent contrôleur : comparaison avec la checklist.
   - Agent analyste : estimation fictive du risque.
   - Agent conseiller : plan de correction.
5. **Résultats** — score indicatif, anomalies classées par gravité et étapes de correction.
6. **Décodeur de courrier** — résumé simplifié, délai et actions à effectuer.
7. **Simulation d’entretien** — cinq questions fictives et retour indicatif sur les réponses.
8. **Coffre-fort** — liste fictive de documents et dates d’expiration.

•	### 4. Scénario de démonstration
Le bouton **« Lancer la démo »** charge le scénario fictif de Sami, étudiant tunisien préparant une demande de visa long séjour pour études au centre de dépôt de Tunis.

Le scénario contient neuf pièces et trois contrôles :
- Relevé bancaire datant de plus de trois mois : anomalie bloquante.
- Attestation d’hébergement non signée : anomalie bloquante.
- Photo d’identité : conforme.

Le score affiché est de **58 % avant correction**. Après validation des trois étapes du plan de correction, le score simulé passe à **85 %**.

Ces scores sont fictifs. Ils ne prédisent pas une décision administrative.

•	### 5. Technologies
- **HTML5** : structure de la page.
- **CSS3** : styles personnalisés et responsive design.
- **JavaScript** : interactions et logique de démonstration.
- **React 18 via CDN** : composants et interface.
- **Babel via CDN** : interprétation du JSX dans le navigateur.
- **Tailwind CSS via CDN** : mise en forme responsive.



•	### 7. Langues
L’interface propose :
- Français (FR).
- Arabe (AR), avec direction droite-vers-gauche (RTL) et traduction partielle des titres et boutons.
- Anglais (EN), avec traduction partielle des textes principaux.

•	### 8. Confidentialité et limites
Cette version est un prototype front-end. Elle ne contient pas de véritable back-end, base de données ni connexion à un service d’IA.

Les analyses, agents, checklists, statistiques communautaires, scores, dates et retours sont simulés avec des données fictives.

Les fichiers ajoutés ne sont pas transmis à un serveur par le prototype. Le consentement affiché est une démonstration d’interface : aucun chiffrement serveur ni mécanisme réel de suppression automatique n’est implémenté.

**Ne pas utiliser de vrais documents sensibles dans cette démonstration.**

•	### 9. Évolutions possibles
- Développer un back-end sécurisé et une base de données.
- Connecter des modèles IA pour lire et contrôler les pièces.
- Construire une base de connaissances fondée sur des sources officielles actualisées.
- Ajouter une authentification et un espace personnel sécurisé.
- Implémenter chiffrement, gestion des consentements et suppression vérifiable des données.
- Mettre en place un réseau réel de bénévoles et professionnels du droit.
- Tester la conformité aux exigences des administrations concernées.

•	### 10. Conclusion
Pré-Guichet propose une expérience simple pour aider les usagers à mieux préparer leurs démarches administratives. Ce prototype illustre le parcours utilisateur et les fonctionnalités envisagées. Il constitue une base de démonstration avant le développement d’une solution complète.

---
**Projet :** Pré-Guichet  
**Version :** Prototype de démonstration  
**Type :** Application web monopage — front-end  
**Données :** Fictives

