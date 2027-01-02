# ⏱️ WorkTracker — Suivi du temps de travail

**WorkTracker** est une application web progressive (PWA) de suivi du temps de travail, pensée pour une utilisation mobile rapide et sans friction. Enregistre tes heures, calcule ton salaire automatiquement, gère tes congés payés et garde un historique complet de tes journées, directement depuis ton téléphone. Disponible en 9 langues et 8 monnaies. Tes données restent sur ton téléphone.

🔗 **Accéder à l'app** : [https://worktracker-two.vercel.app](https://worktracker-two.vercel.app)

---

## 👀 Aperçu de l'app

<table>
  <tr>
    <td align="center"><img src="screenshots/calendrier.png" alt="Écran Calendrier : taux horaire, calendrier du mois avec jours fériés en rouge et congés, saisie des heures" width="240"><br><b>Calendrier</b></td>
    <td align="center"><img src="screenshots/statistiques.png" alt="Écran Statistiques : heures et salaire estimé par semaine, mois et période" width="240"><br><b>Statistiques</b></td>
    <td align="center"><img src="screenshots/historique.png" alt="Écran Historique : liste des journées avec heures et montant" width="240"><br><b>Historique</b></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/conges.png" alt="Écran Congés : compte à rebours avant les vacances, jours restants, congés N-1 et N, pose d'un congé, d'un arrêt maladie ou d'une autre absence" width="240"><br><b>Congés payés</b></td>
    <td align="center"><img src="screenshots/reglages.png" alt="Écran Réglages : langue, monnaie, thème et style" width="240"><br><b>Réglages</b></td>
    <td align="center"><img src="screenshots/sauvegarde.png" alt="Bas de l'écran Réglages : exporter et importer une sauvegarde" width="240"><br><b>Sauvegarde</b></td>
  </tr>
</table>

*Captures réalisées avec des données d'exemple.*

## 🎨 4 styles au choix, en clair ou en sombre

<table>
  <tr>
    <td align="center"><img src="screenshots/style-original.png" alt="Style Original en thème clair" width="180"><br><b>Original</b></td>
    <td align="center"><img src="screenshots/style-pixel.png" alt="Style Pixel en thème sombre : vert façon vieil écran" width="180"><br><b>Pixel</b></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/style-coucher-de-soleil.png" alt="Style Coucher de soleil en thème sombre : bleu nuit, titres en néon orange" width="180"><br><b>Coucher de soleil</b></td>
    <td align="center"><img src="screenshots/style-bd.png" alt="Style BD en thème clair : fond jaune à petits points, titre dans une bulle" width="180"><br><b>BD</b></td>
  </tr>
</table>

---

## 📱 Les 5 onglets

| Onglet | Description |
|---|---|
| 📆 **Calendrier** | Saisie manuelle des heures de travail (arrivée, départ, pause). Jours fériés en rouge et congés affichés. Bouton « Sélectionner » pour supprimer des sessions du jour. |
| 📊 **Stats** | Statistiques de la semaine en cours (lundi → dimanche), du mois en cours et de n'importe quel mois au choix, avec le salaire brut estimé (heures sup comprises), le net estimé, les paniers repas et une barre de progression vers ton objectif d'heures. |
| 📋 **Historique** | Liste de toutes les sessions, rangées par mois selon la date travaillée, avec durée et pause de chaque journée. Bouton « Sélectionner » pour en supprimer plusieurs d'un coup. |
| ☀️ **Congés** | Soldes N-1 et N calculés d'après les jours saisis (droit français), compte à rebours avant les prochaines vacances, pose de congés et suppression par sélection. |
| ⚙️ **Réglages** | Rangés en 4 groupes. **Général** : paie (à l'heure ou au mois, heures sup, retenues, panier repas), objectif d'heures, réglages des congés (région, unité, soldes de départ). **Apparence** : thème clair / sombre, style (Original, Pixel, Coucher de soleil, BD), police d'origine, transparence des barres. **Langue et monnaie**. **Mes données** : rapport Excel / PDF, sauvegarde et restauration (JSON). |

---

## ✨ Fonctionnalités principales

- 📝 **Saisie manuelle des heures** avec gestion des pauses (en minutes)
- 🌍 **9 langues** : français, anglais, allemand, espagnol, portugais, italien, néerlandais, polonais, turc
- 💱 **8 monnaies** : € $ £ ₺ CHF zł R$ CA$ (le symbole change, pas les montants)
- 📊 **Statistiques** par semaine, par mois ou pour un mois au choix
- 🌙 **Horaires de nuit** gérés (ex. 22h → 6h, la fin est comptée le lendemain)
- 💰 **Calcul automatique du salaire** selon ton taux horaire, avec le **net estimé** (réduction légale de 11,31 % sur les heures sup) et un bouton **« Calculer avec ma fiche de paie »** qui trouve tes vraies retenues
- 🗓️ **Payé à l'heure ou au mois** : en mensualisé, 151,67 h de base chaque mois (35 h × 52 semaines ÷ 12), plus les heures sup
- ⏰ **Heures supplémentaires** comptées par semaine : +25 % de la 36e à la 43e heure, +50 % dès la 44e (taux modifiables selon ton accord d'entreprise)
- 🥪 **Panier repas** par jour travaillé, avec une durée minimum (souvent 6 h selon la convention collective) , ajouté au net sans retenue comme sur la fiche de paie
- ☀️ **Congés payés** : soldes N-1 et N estimés en jours ouvrables ou ouvrés, congés affichés sur le calendrier, salaire des jours posés compté dans les Stats
- 🤒 **Arrêts maladie et absences** : l'arrêt maladie fait acquérir 2 jours par mois (24 max), l'accident du travail, la maternité ou la paternité comptent comme du travail ; un arrêt pendant les congés payés rend les jours couverts
- ⏳ **Compte à rebours** avant tes prochains congés payés, en jours, heures, minutes et secondes
- 📅 **Jours fériés** de métropole, d'Alsace-Moselle ou d'outre-mer selon ta région : en rouge sur le calendrier, avec leur nom quand tu appuies dessus
- 🎯 **Objectif d'heures** par semaine et par mois, avec une barre de progression dans Stats
- 📄 **Rapport Excel / PDF** : choisis la période et coche ce que tu veux ajouter (pointages, heures, salaire, paniers, congés)
- 🗑️ **Suppression par sélection** : petits cercles à cocher et bouton Supprimer dans le Calendrier, l'Historique et les Congés
- 💾 **Sauvegarde et restauration** des données via export/import de fichier JSON
- 🌗 **Thème clair / sombre** et 4 styles au choix, chacun avec sa propre police (ou la police d'origine, au choix)
- ⏱️ **Écran de démarrage** animé avec le logo de l'app, aux couleurs du style choisi

---

## 🗓️ Historique des versions

| Version | Date | Nouveautés |
|---|---|---|
| 2.11.1 | 2 janv. 2027 | Polices intégrées à l'appli : plus rien n'est demandé à Google, et chaque style garde sa police sans Internet |
| **2.11** | 2 janv. 2027 | Nouveaux styles originaux : Pixel, Coucher de soleil et BD (ils remplacent les anciens, ton choix suit tout seul) ; noms des styles traduits ; l'appli s'appelle WorkTracker dans toutes les langues |
| **2.10** | 30 déc. 2026 | Mode sombre en vrai noir pour deux styles : sur un écran OLED, les pixels du fond sont éteints |
| **2.9** | 27 déc. 2026 | Salaire des congés payés : ajouté au salaire si tu es payé à l'heure (7 h par jour, semaine de 5 jours), déjà compris si tu es payé au mois, même pour un mois entier en congé ; affiché dans Stats et dans le rapport Excel / PDF |
| 2.8.2 | 13 déc. 2026 | La fenêtre du rapport Excel / PDF est en verre : sa transparence suit le réglage des barres |
| 2.8.1 | 13 déc. 2026 | Le PDF du rapport est créé directement dans l'appli et téléchargé comme l'Excel (il ne s'ouvrait pas dans l'appli installée sur iPhone) |
| 2.8.0 | 13 déc. 2026 | Objectif d'heures (semaine et mois) ; rapport Excel / PDF avec cases à cocher ; Réglages rangés en groupes (réglages des congés déplacés dedans) ; bouton « Police d'origine » ; suppression par sélection dans Calendrier, Historique et Congés ; Historique séparé par mois |
| 2.7.2 | 13 déc. 2026 | Stats : le salaire net s'affiche en gros, le brut en petit dessous |
| 2.7.1 | 12 déc. 2026 | Transparence des barres réglable jusqu'à 90 % (au lieu de 70 %) |
| **2.7** | 12 déc. 2026 | Option « Payé au mois » : 151,67 h de base par mois plus les heures sup, comme sur une fiche de paie mensualisée |
| **2.6** | 12 déc. 2026 | Net estimé plus juste (réduction sur les heures sup, panier sans retenue, vérifié sur un vrai bulletin), bouton « Calculer avec ma fiche de paie » |
| **2.5** | 12 déc. 2026 | Heures supplémentaires (+25 % / +50 %), salaire net estimé, panier repas, carte Paie dans Réglages |
| **2.4** | 12 déc. 2026 | Curseur de transparence du haut et de la barre du bas dans Réglages, haut de l'écran arrondi |
| 2.3.1 | 12 déc. 2026 | Barre du bas un peu plus transparente dans tous les styles |
| **2.3** | 12 déc. 2026 | Nouvelle barre du bas : pilule flottante en verre, icônes seules |
| 2.2.1 | 16 nov. 2026 | Le bouton de l'onglet Congés affiche « Arrêt maladie » ou « Autre absence » selon le type choisi |
| **2.2** | 11 nov. 2026 | Compte à rebours avant les vacances, arrêt maladie possible pendant les congés payés (jours rendus), deux nouveaux styles, police de chaque style dans toute l'app |
| **2.1** | 8 nov. 2026 | Arrêts maladie et autres absences dans le calcul des congés, jours fériés d'Alsace-Moselle et d'outre-mer, jours fériés en rouge sur le calendrier avec leur nom |
| 2.0.1 | 8 nov. 2026 | Écran de démarrage masqué si les animations sont réduites sur le téléphone |
| **2.0** | 7 nov. 2026 | Congés payés (soldes N-1 et N), nouveau logo, écran de démarrage, sauvegarde déplacée dans Réglages, commande vocale retirée |
| 1.4.1 | 25 oct. 2026 | Traductions corrigées, onglets raccourcis |
| **1.4** | 25 oct. 2026 | 9 langues et 8 monnaies |
| **1.3** | 24 oct. 2026 | Trois nouveaux styles, dernière pause mémorisée |
| **1.2** | 11 oct. 2026 | Nouveau design : police, icônes, animations discrètes |
| 1.1.1 | 7 oct. 2026 | Corrections : commande vocale, pause négative, export sur iPhone |
| **1.1** | 19 sept. 2026 | Thème clair / sombre, commande vocale |
| **1.0** | 30 mai 2026 | Première version : saisie des heures et calcul du salaire |

Le numéro de version s'affiche tout en bas de l'onglet **Réglages**.

---

## 📲 Installation sur mobile

### 🍏 iPhone (Safari)

1. Ouvre [https://worktracker-two.vercel.app](https://worktracker-two.vercel.app) dans **Safari**
2. Appuie sur l'icône **Partage** (le carré avec une flèche vers le haut) 🔗
3. Sélectionne **Sur l'écran d'accueil** ➕
4. Confirme en appuyant sur **Ajouter**

L'application apparaît alors comme une app native sur ton écran d'accueil. 🎉

### 🤖 Android (Chrome)

1. Ouvre [https://worktracker-two.vercel.app](https://worktracker-two.vercel.app) dans **Chrome**
2. Appuie sur le menu **⋮** (les 3 points en haut à droite)
3. Sélectionne **Ajouter à l'écran d'accueil**
4. Confirme l'ajout

L'application s'installe comme une app classique, avec son icône dédiée. 🎉

💾 Pense à exporter régulièrement tes données (tout en bas de l'onglet **Réglages**) : elles sont perdues si tu désinstalles l'app.
