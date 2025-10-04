# 🪶 PlumeIA - Éditeur WYSIWYG avec IA multi-providers

**PlumeIA** est un éditeur de texte enrichi moderne qui intègre plusieurs intelligences artificielles (OpenAI, Mistral AI, Claude) pour vous assister dans la rédaction, correction, traduction et génération de contenu.

[![Version](https://img.shields.io/badge/version-2.0-blue.svg)](https://github.com/Guillaume29200/PlumeIA)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![PHP](https://img.shields.io/badge/PHP-8.0+-purple.svg)](https://php.net)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow.svg)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

---

## ✨ Fonctionnalités principales

### 📝 Édition avancée
- **Éditeur WYSIWYG** complet avec barre d'outils intuitive
- **Formatage riche** : gras, italique, listes, titres, citations
- **Insertion multimédia** : images (upload/URL), vidéos (YouTube, Vimeo, TikTok, Dailymotion, Twitch)
- **Gestion des polices** : 29 Google Fonts avec preview en temps réel
- **Emojis** : sélecteur avec catégories, recherche, favoris et récents
- **Mode développeur** : édition de code avec coloration syntaxique Prism.js

### 🤖 Assistance IA intégrée
- **3 providers au choix** : OpenAI (ChatGPT), Mistral AI, Claude (Anthropic)
- **Génération de texte** : articles, blogs, contenus marketing
- **Génération HTML** : pages web complètes avec preview
- **Correction orthographique** : relecture et amélioration grammaticale
- **Traduction** : 10+ langues + langues fictives fun (Klingon, Dothraki, etc.)
- **Sélection dynamique** : choisissez provider et modèle pour chaque action

### 🛠️ Fonctionnalités avancées
- **Preview en temps réel** : visualisation avec auto-refresh
- **Mode plein écran** : prévisualisation immersive
- **Auto-sauvegarde** : localStorage toutes les 30 secondes
- **Export HTML** : téléchargement en fichier `.html`
- **Nettoyage de collage** : détection automatique Word/Google Docs
- **Raccourcis clavier** : Ctrl+B/I/U, Ctrl+P, etc.
- **Système de plugins** : architecture modulaire extensible

---

## 📚 Documentation

### Démarrage rapide
- **[Installation](Installation)** - Configuration et prérequis
- **[Configuration des API](Configuration-API)** - Ajout des clés IA
- **[Guide utilisateur](Guide-Utilisateur)** - Utilisation de l'éditeur

### Fonctionnalités
- **[Assistance IA](Fonctionnalites-IA)** - Toutes les capacités IA
- **[Éditeur de code](Mode-Developpeur)** - Mode développeur avancé
- **[Gestion des médias](Medias)** - Images et vidéos
- **[Polices et styles](Styles)** - Personnalisation visuelle

### Développement
- **[Architecture](Architecture)** - Structure du projet
- **[Système de plugins](Plugins)** - Créer vos propres plugins
- **[API Reference](API-Reference)** - Documentation technique
- **[Contribution](Contribution)** - Contribuer au projet

### Support
- **[Comparatif IA](Comparatif-IA)** - OpenAI vs Mistral vs Claude
- **[FAQ](FAQ)** - Questions fréquentes
- **[Dépannage](Troubleshooting)** - Résolution de problèmes

---

## 🚀 Démarrage rapide

```bash
# 1. Cloner le repository
git clone https://github.com/Guillaume29200/PlumeIA.git

# 2. Configurer les clés API
cp config/ia-config.example.php config/ia-config.php
# Éditer ia-config.php avec vos clés

# 3. Installer HTMLPurifier (optionnel mais recommandé)
composer install

# 4. Ouvrir dans un navigateur
http://localhost/PlumeIA/
```

---

## 🎯 Technologies

| Technologie | Usage |
|-------------|-------|
| **PHP 8.4+** | Backend, gestion API |
| **JavaScript ES6+** | Frontend, plugins |
| **Bootstrap 5.3** | Interface utilisateur |
| **Prism.js** | Coloration syntaxique |
| **Google Fonts** | 29 polices intégrées |
| **HTMLPurifier** | Sécurité XSS (optionnel) |

---

## 🤝 Providers IA supportés

<table>
  <tr>
    <td align="center">
      <img src="https://mistral.ai/images/logo_hubc88c4ece131b91c7cb753f40e9e1cc5_2589_256x0_resize_q97_h2_lanczos_3.webp" width="80" /><br>
      <b>Mistral AI</b>
    </td>
    <td align="center">
      <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/8a/Claude_AI_logo.svg/1024px-Claude_AI_logo.svg.png" width="80" /><br>
      <b>Claude</b>
    </td>
    <td align="center">
      <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4d/OpenAI_Logo.svg/1024px-OpenAI_Logo.svg.png" width="80" /><br>
      <b>OpenAI</b>
    </td>
  </tr>
</table>

---

## 📊 Statistiques

- **12 plugins** inclus par défaut
- **29 polices Google Fonts** disponibles
- **5 plateformes vidéo** supportées
- **3 providers IA** configurables
- **10+ langues** de traduction

---

## 📝 License

PlumeIA est distribué sous licence **MIT**. Voir [LICENSE](LICENSE) pour plus d'informations.

---

## 🙏 Remerciements

Développé avec passion pour la communauté gaming et eSport.

**Projet lié :**
- [eSport-CMS](https://esport-cms.net) - CMS pour équipes gaming
- [FPSmeter](https://fpsmeter.esport-cms.net/) - Monitoring serveurs de jeux
- [GameServer-Hub](https://gameserver-hub.com/) - Gestion serveurs automatisée

---

💡 **Besoin d'aide ?** Consultez la [FAQ](FAQ) ou ouvrez une [issue](https://github.com/votre-repo/PlumeIA/issues).