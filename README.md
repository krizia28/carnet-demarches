# Carnet de recherches et de démarches — TSSR

Site statique en français pour partager les recherches d'emploi, les sources d'enquête métier et les réponses aux demandes de stage ou d'immersion dans le cadre d'un projet de transition vers le métier TSSR. Aucune compilation, aucun script et aucune ressource externe ne sont nécessaires.

## Éléments documentés et à valider

Le site reprend les statuts qui apparaissent dans les pièces fournies. Vérifier les points marqués avant une publication publique :

- [ ] Les deux demandes de stage envoyées à **2ISR** et **Bodet** le **16 septembre 2026** concernent la période du **21 juin au 13 août 2027**. Aucune réponse à ces demandes n'apparaît dans les captures reçues. Confirmer le nom exact de 2ISR et actualiser les statuts si d'autres réponses sont arrivées.
- [ ] Le message de **Cholet Agglomération** du **9 novembre 2026** indique que la candidature de stage n'a pas été retenue, en citant la charge de travail et les possibilités d'accueil limitées.
- [ ] La réponse d'**Almeria** du **1er décembre 2026** indique que l'entreprise n'accueille pas de stagiaires et privilégie les contrats d'alternance.
- [ ] Le courriel d'**E.Leclerc Cholet Sud** du **3 décembre 2026** refuse la candidature et indique que le dossier sera conservé jusqu'à douze mois maximum. Le type de candidature (emploi ou stage) n'est pas visible dans la capture et reste à confirmer.
- [ ] Le courriel d'**Eram magasin** du **31 octobre 2026** précise qu'en l'absence de réponse sous un mois, la candidature spontanée est considérée comme non retenue. L'échéance indiquée est passée, mais les captures fournies ne confirment pas si une réponse ultérieure est arrivée : vérifier le statut final.
- [ ] Les messages de candidature du 16 septembre 2026 mentionnent une entrée en formation ENI en **janvier 2027**. Cette date décrit ce qui était indiqué dans ces anciens courriels ; la vérifier avant de la reprendre comme information actuelle.
- [ ] L'analyse d'employabilité porte sur six annonces France Travail actualisées entre le **14 octobre et le 5 novembre 2026** : 215GSJY, 7928667, 8205709, 215FRJP, 214SSFW et 8557211. Ces annonces constituent un échantillon daté ; ne pas les présenter comme des postes encore ouverts sans vérification.
- [ ] Deux annonces affichent « débutant accepté » sans durée d'expérience détaillée : support utilisateurs junior (215GSJY) et support informatique (7928667). L'annonce de proximité (8205709) affiche aussi « débutant accepté », mais demande ensuite trois ans d'expérience similaire dans le profil détaillé ; cette divergence est signalée sur la page.
- [ ] L'offre K-LINE (8557211) mentionne Bac+3 et trois ans d'expérience dans le descriptif, alors que le critère France Travail extrait indique deux ans. La divergence est signalée ; conserver les deux indications si la page est mise à jour.
- [ ] L'offre d'exploitation informatique 214SSFW porte surtout sur SAP, l'accompagnement opérationnel et les flux logistiques ; le profil indique huit ans d'expérience et un Bac+2 en logistique. Elle est présentée comme une fonction adjacente, pas comme un poste débutant d'administration systèmes/réseaux.
- [ ] Relier les compétences aux contenus exacts de la formation ENI après vérification du programme officiel. Les offres montrent des attentes fréquentes en support utilisateurs, diagnostic d'incidents, Windows, gestion de parc et documentation, ainsi que des outils propres à certains employeurs (Sage, SAP, Workspace One).
- [ ] Aucun salaire n'est repris sur la page publique. Les six offres sont citées par numéro France Travail, intitulé, zone et date d'actualisation.
- [ ] Compléter les recherches d'offres et les sources d'enquête métier : intitulés, URL ou référence, date de consultation, notes d'entretien et principaux enseignements.
- [ ] Reconfirmer l'accord de principe écrit de LACROIX pour un stage de huit semaines, soumis aux démarches RH et administratives, ainsi que l'état des contacts exploratoires auprès de Brioche Pasquier.
- [ ] La difficulté d'organiser une immersion évoquée par une consultante n'est pas présentée comme un refus formel. Ajouter séparément tout refus d'immersion effectivement reçu.
- [ ] Décider si les noms des personnes et organisations peuvent être publiés. Obtenir l'accord nécessaire pour toute personne identifiable ; remplacer un nom par son rôle en cas de doute.
- [ ] Les captures contiennent des adresses électroniques, un numéro de téléphone et la mention d'un CV joint. Ne pas publier ces coordonnées, le CV ni les courriels originaux. Utiliser uniquement des résumés datés comme sur le site.
- [ ] Relire les dates et statuts avant chaque mise à jour. Ne pas ajouter de salaire ni d'information familiale ou de santé.

### Format conseillé pour une entrée

`Date · Type de démarche · Entreprise/organisme · Objet · Réponse ou résultat · Source (courriel, échange, URL, document) · Suite donnée`

Une réponse positive de principe, une piste exploratoire, une difficulté d'organisation et un refus explicite doivent rester clairement différenciés.

## Déploiement sur GitHub Pages

1. Connectez-vous à GitHub et créez un dépôt, par exemple `projet-transition-tssr`. Pour un site de compte, le dépôt peut s'appeler `<votre-identifiant>.github.io`.
2. À la racine du dépôt, ajoutez les fichiers `index.html`, `styles.css`, `README.md` et `.nojekyll` de ce dossier.
3. Ouvrez **Settings → Pages** dans le dépôt.
4. Dans **Build and deployment**, choisissez **Deploy from a branch**.
5. Sélectionnez la branche `main` et le dossier `/ (root)`, puis cliquez sur **Save**.
6. Attendez la fin du déploiement affiché dans l'onglet **Actions** ou dans la section **Pages**. Pour un dépôt de projet, l'adresse sera généralement `https://<votre-identifiant>.github.io/projet-transition-tssr/`. Pour le dépôt de compte, elle sera `https://<votre-identifiant>.github.io/`.
7. Ouvrez l'adresse publiée et vérifiez l'affichage sur téléphone et ordinateur, les liens, les dates et les informations rendues publiques.

Les chemins vers les ressources sont relatifs (`styles.css`) afin de fonctionner à la racine comme dans un dépôt de projet GitHub Pages. Aucun domaine personnalisé n'est nécessaire.
