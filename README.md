# 🧪 Test Technique – Développeur React Native (Mission Freelance)

---

## 📍 Contexte

Bienvenue 👋

Ce test technique a pour but d’évaluer ta capacité à **concevoir, développer et livrer une application mobile complète** avec React Native dans des conditions proches d’un projet réel.

Notre objectif n’est pas d’obtenir une application parfaite, mais d’observer **ta façon de réfléchir, structurer, coder et livrer**.  
Nous recherchons un développeur capable de :  

- 🚀 Travailler **en autonomie complète**  
- 🧱 Structurer une base de code propre, claire et maintenable  
- 📱 Livrer **une fonctionnalité mobile de bout en bout**  
- 🔄 Gérer les aspects **CI/CD et déploiement**  
- 🎞️ Concevoir des **animations modernes** orientées produit

⏱️ **Temps recommandé : 5h maximum**  
📱 **Stack : React Native + TypeScript** (Expo ou CLI libre)  
📤 **Livrables : Code + README + vidéo courte de démo**

---

## 📦 L’application à développer : “Taskly”

Crée une petite application mobile de gestion de tâches nommée **Taskly**, qui permet à l’utilisateur de :

- 📋 Consulter la liste de ses tâches  
- ✏️ Créer une nouvelle tâche  
- ✅ Marquer une tâche comme terminée  
- 🗑️ Supprimer une tâche  
- 💾 Persister les données localement  
- 📶 Synchroniser les tâches depuis une API (mockée ou réelle)

👉 Tu peux utiliser une API publique, créer une simple API Node.js, ou simplement mocker des données localement.

---

## 🧱 Fonctionnalités attendues

### 🖥️ Écrans

1. **Liste des tâches**  
   - Affichage des tâches existantes  
   - Bouton “+” pour ajouter une tâche  

2. **Création / Édition de tâche**  
   - Champ texte + bouton pour sauvegarder  

3. *(Optionnel)* **Détail d’une tâche**  
   - Vue détaillée (description, date, etc.)

---

## ✨ Partie Animations & UI – FAB radial

Nous voulons évaluer ta capacité à créer une interaction avancée.  
Ajoute un **FAB (Floating Action Button)** en bas à droite qui, lorsqu’on clique dessus, **déploie les actions disponibles de façon radiale** autour du bouton.

### ✅ Exigences FAB radial

- 🌐 3 à 5 actions apparaissent en **demi-cercle ou arc** autour du FAB, **centrées sur lui**  
- 🎯 Les actions sont **animées** avec une transition fluide (spring ou easing)  
- ➕ Le FAB tourne de **“+” vers “×”** à l’ouverture  
- 🪄 Un **tap sur le backdrop** ou sur le bouton **ferme le menu**  
- 🔙 Le **bouton “Retour” Android** doit aussi fermer le menu  
- ⚙️ Respecter **reduce motion** si activé dans les préférences système  
- ✨ (Bonus) Ajouter un petit **stagger** entre les actions pour un effet plus naturel

💡 **Exemples d’actions :**  
- ➕ Créer une tâche  
- 🔄 Synchroniser les données  
- 🔍 Filtrer les tâches  
- ⚙️ Ouvrir les paramètres *(optionnel)*

---

## ☁️ CI/CD & Déploiement

Nous voulons également mesurer ta compréhension de la livraison continue :

- 🛠️ Mets en place une **pipeline CI/CD** (ex. GitHub Actions) qui :  
  - Build l’application  
  - Lance les tests (si présents)  
- 📦 *(Bonus)* Génère un **APK** ou une build Expo installable

---

## 📄 Documentation demandée

Ton projet doit contenir un fichier **README.md** complet incluant :

- 📦 Instructions d’installation et de lancement  
- 🏗️ Explication de l’architecture et des choix techniques  
- 🔄 Explication de la pipeline CI/CD  
- 🎞️ Section “Animations” décrivant ton approche FAB radial (durées, easing, accessibilité)  
- 🛠️ Améliorations possibles pour une version future

📽️ Fournis également une **courte vidéo (20–30s)** ou un **GIF** montrant l’application en action.

---

## 🧪 Détails techniques

- 🧑‍💻 **Langage** : TypeScript obligatoire  
- 📚 **Librairies autorisées** :  
  - `react-native-reanimated`  
  - `react-native-gesture-handler`  
  - `moti`  
  - `expo`  
- ❌ **Interdit** : utiliser des bibliothèques toutes faites pour le FAB ou les menus radiaux

---

## 📊 Critères d’évaluation (100 pts)

| Axe | Points | Détails |
|-----|--------|--------|
| 🏗️ **Architecture & Organisation** | 20 | Structure, séparation des responsabilités |
| ✍️ **Qualité du code** | 20 | Lisibilité, typage, réutilisabilité |
| 📱 **Fonctionnalités** | 15 | Respect des specs, gestion des erreurs |
| 🎞️ **Animations & FAB radial** | 15 | Fluidité, UX, gestures, accessibilité |
| ☁️ **CI/CD & Déploiement** | 10 | Pipeline fonctionnelle, build réussie |
| 📖 **Documentation** | 10 | README clair, explication des choix |
| 🤝 **Autonomie & Prise d’initiative** | 10 | Approche globale, idées, polish |

💡 **Bonus points** : tests unitaires, dark mode, haptics, build disponible sur Expo ou TestFlight.

---

## 📬 Livrables attendus

- 📁 Code source complet (GitHub/GitLab/ZIP)  
- 📄 README complet  
- 🎥 Vidéo ou GIF de démonstration  
- 📦 *(Bonus)* Lien vers APK ou build

---

## ✅ Checklist avant livraison

- [ ] L’application se lance sans erreur  
- [ ] Le FAB radial fonctionne comme décrit  
- [ ] La persistance locale est fonctionnelle  
- [ ] L’UX est fluide et réactive  
- [ ] La pipeline CI/CD fonctionne  
- [ ] Le README est complet et clair  
- [ ] Une vidéo ou un GIF est inclus

---

## 📅 Délai & recommandations

- ⏱️ Temps recommandé : **5 heures maximum**  
- 📤 Délai de rendu : **72h** après réception de ce test  
- 🧠 Conseil : *Mieux vaut une version simple, propre et fluide qu’une version complexe bâclée.*

---

## 💡 Tips pour faire bonne impression

✅ Soigne la **structure** de ton projet  
✅ Explique tes **choix techniques** dans le README  
✅ Mets en avant ta capacité à penser **“produit”**  
✅ Utilise les **bonnes pratiques d’animation** et pense à l’accessibilité  
✅ Va au-delà du strict minimum si tu as du temps *(bonus très appréciés)*

---

## 📌 Résultat attendu

À la fin de ce test, nous devons pouvoir :

- 🧪 Cloner ton projet  
- ▶️ Lancer l’application sans erreur  
- 📱 Tester l’app sur un appareil ou émulateur  
- 🧠 Comprendre tes choix techniques clairement  
- ✨ Observer une interaction FAB moderne et bien pensée