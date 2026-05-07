# Matrice d'audit — Conformité RGPD & Cybersécurité

Outil web autonome pour auditer la conformité d'un site internet français au regard du RGPD, de la LCEN, des recommandations CNIL et des bonnes pratiques OWASP/ANSSI.

## Utilisation

Ouvrez `index.html` dans un navigateur, ou consultez la version en ligne sur GitHub Pages.

L'outil fonctionne entièrement côté client : aucune donnée d'audit n'est transmise à un serveur. Toutes les saisies sont stockées dans le `localStorage` du navigateur.

## Fonctionnalités

- 43 points de contrôle répartis en 7 étapes (identification, mentions légales, politique RGPD, cookies, sécurité technique, formulaires, synthèse)
- Score global pondéré et scores par étape calculés automatiquement
- Niveaux de risque (Critique / Moyen / Faible) et priorités de traitement (1 à 3)
- Export et import au format JSON
- Impression PDF
- Filtres rapides (à traiter, non conformes, partiels, etc.)

## Référentiels mobilisés

LCEN art. 6, RGPD, lignes directrices CNIL (cookies 2020), OWASP Top 10, recommandations ANSSI.
