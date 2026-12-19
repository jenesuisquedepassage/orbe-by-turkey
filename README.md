# Orbe by Turkey

Interface graphique (façon Steam Switcher) pour valider les quêtes Orb de Discord sans installer les jeux.
Réécriture nettoyée de [strykey/orbshacker](https://github.com/strykey/orbshacker).

## Utilisation

1. Télécharge `Orbe_by_Turkey.bat` dans la dernière [release](../../releases).
2. Double-clique dessus. Python 3 est requis : s'il manque, le script te donne la commande `winget` à coller.
3. L'interface s'ouvre dans ton navigateur, suis les étapes affichées.
4. Laisse la fenêtre noire ouverte tant que tu utilises l'appli.

## Sécurité

- Aucun accès à ton token Discord, aucune donnée envoyée.
- Le serveur local écoute uniquement sur `127.0.0.1`.
- Seules connexions : API Discord (liste des jeux), recherche Steam, API GitHub (vérification des mises à jour).

> ⚠️ Falsifier des quêtes peut violer les conditions d'utilisation de Discord. À utiliser à tes risques.
