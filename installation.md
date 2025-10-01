# 📥 Installation de PlumeIA

PlumeIA peut être intégré facilement à vos projets web.  

## Pré-requis

- Serveur PHP 8.4 ou supérieur
- Navigateur moderne (Chrome, Firefox, Edge)
- Clés API pour au moins un provider IA (OpenAI, Mistral, Claude)

## Étapes d'installation

1. **Télécharger PlumeIA**  
   Télécharger directement plumeAI sur votre pc
2. **Configurer les clés API**  
   Rendez-vous dans le repertoire <b>/config/</b> editer le fichier : <b>ia-config.php</b>

```php
<?php
return [
    // Provider par défaut "chatgpt" , "mistralai" ou "claude"
    "default_provider" => "mistralai",

    // Liste des providers disponibles
    "providers" => [
        "mistralai" => [
            "api_key" => "CLE_MISTRAL_ICI"
        ],
        "chatgpt" => [
            "api_key" => "CLE_OPENAI_ICI"
        ],
        "claude" => [
            "api_key" => "CLE_CLAUDE_ICI"
        ],
    ]
];

```