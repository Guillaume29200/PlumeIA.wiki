# 📥 Installation de PlumeIA

Ce guide vous accompagne dans l'installation et la configuration initiale de PlumeIA.

---

## ⚙️ Prérequis

### Serveur
- **PHP 8.4 ou supérieur**
- **Serveur web** : Apache, Nginx, ou serveur PHP intégré
- **Extensions PHP** : `json`, `curl`, `mbstring`

### Optionnel (recommandé)
- **Composer** pour HTMLPurifier (sécurité XSS)
- **SSL/HTTPS** pour sécuriser les clés API

### Navigateurs supportés
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Opera 76+

---

## 📦 Installation

### Méthode 1 : Clonage Git (recommandé)

```bash
# Cloner le repository
git clone https://github.com/Guillaume29200/PlumeIA.git
cd PlumeIA

# Configurer les permissions
chmod 755 js/plugins
chmod 644 config/*.php

# Copier le fichier de configuration
cp config/ia-config.example.php config/ia-config.php
```

### Méthode 2 : Téléchargement ZIP

1. Télécharger la [dernière release](https://github.com/Guillaume29200/PlumeIA/releases)
2. Extraire l'archive dans votre dossier web
3. Copier `config/ia-config.example.php` → `config/ia-config.php`

---

## 🔧 Configuration des clés API

Éditez `config/ia-config.php` :

```php
<?php
return [
    "default_provider" => "mistralai", // ou "claude" ou "chatgpt"
    
    "providers" => [
        "mistralai" => [
            "api_key" => "VOTRE_CLE_MISTRAL_ICI"
        ],
        "claude" => [
            "api_key" => "VOTRE_CLE_ANTHROPIC_ICI"
        ],
        "chatgpt" => [
            "api_key" => "VOTRE_CLE_OPENAI_ICI"
        ]
    ]
];
```

### Obtenir les clés API

| Provider | URL | Coût initial |
|----------|-----|--------------|
| **Mistral AI** | [console.mistral.ai](https://console.mistral.ai) | Gratuit (crédits offerts) |
| **Claude** | [console.anthropic.com](https://console.anthropic.com) | 5€ minimum |
| **OpenAI** | [platform.openai.com](https://platform.openai.com) | 5$ minimum |

---

## 📚 Installation de HTMLPurifier (optionnel)

Pour une sécurité renforcée contre les attaques XSS :

```bash
# Avec Composer
composer require ezyang/htmlpurifier

# Ou téléchargement manuel
# Télécharger depuis http://htmlpurifier.org/
# Extraire dans vendor/ezyang/htmlpurifier/
```

PlumeIA détecte automatiquement HTMLPurifier s'il est présent.

---

## 🚀 Lancement

### Serveur local (développement)

```bash
# PHP built-in server
php -S localhost:8000

# Ouvrir dans le navigateur
http://localhost:8000
```

### Serveur Apache

1. Placer PlumeIA dans `/var/www/html/PlumeIA/`
2. Accéder via `http://localhost/PlumeIA/`

### Serveur Nginx

Configuration exemple :

```nginx
server {
    listen 80;
    server_name plumeai.local;
    root /var/www/PlumeIA;
    index index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;
        fastcgi_index index.php;
        include fastcgi_params;
    }
}
```

---

## ✅ Vérification de l'installation

### 1. Interface chargée
- Ouvrez l'éditeur dans votre navigateur
- Vérifiez que la toolbar s'affiche

### 2. Console navigateur (F12)
Vous devriez voir :
```
[editor] 🚀 Démarrage du chargement des plugins...
[editor] 12 plugins détectés: [...]
[editor] ✅ Éditeur initialisé avec succès
```

### 3. Test IA
1. Cliquez sur **🤖 Assistance IA**
2. Vérifiez que les providers se chargent
3. Testez une génération de texte simple

---

## 🔒 Sécurité

### Protéger les clés API

**Ne jamais commiter `ia-config.php` !**

Ajoutez à `.gitignore` :
```
config/ia-config.php
config/ia-config-*.php
vendor/
```

### Permissions recommandées

```bash
# Fichiers
find . -type f -exec chmod 644 {} \;

# Dossiers
find . -type d -exec chmod 755 {} \;

# Config sensible
chmod 600 config/ia-config.php
```

---

## 🐛 Problèmes courants

### Erreur "Fichier de config introuvable"
```bash
# Vérifier que le fichier existe
ls -la config/ia-config.php

# S'il n'existe pas
cp config/ia-config.example.php config/ia-config.php
```

### Plugins ne se chargent pas
```bash
# Vérifier les permissions
chmod 755 js/plugins
chmod 644 js/plugins/*.js
```

### Clé API refusée
- Vérifiez que la clé est correcte (copier-coller complet)
- Vérifiez les crédits disponibles sur votre compte IA
- Testez avec `curl` pour isoler le problème

---

## ⏭️ Prochaines étapes

- **[Configuration API](Configuration-API)** - Configuration avancée
- **[Guide utilisateur](Guide-Utilisateur)** - Utiliser l'éditeur
- **[Plugins](Plugins)** - Personnaliser PlumeIA

---

💡 **Besoin d'aide ?** Consultez le [Troubleshooting](Troubleshooting) ou ouvrez une [issue](https://github.com/votre-repo/PlumeIA/issues).