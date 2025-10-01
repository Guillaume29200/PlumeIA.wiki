# 🧩 Développement & Plugins

PlumeIA est **extensible** via des plugins JavaScript.

## Créer un plugin

1. Créez un fichier dans `js/plugins/`.
2. Utilisez la fonction `registerPlugin({name, init})`.
3. Accédez à l’éditeur via `editor` et à l’état via `state`.

### Exemple simple
```javascript
registerPlugin({
    name: "mon-plugin",
    init({editor, state}) {
        console.log("Plugin chargé !");
    }
});