# Cudy SMS · LT400 EU V3.0

Lecteur local de SMS pour Tampermonkey dans Microsoft Edge. Version 0.2.2, testée en simulation. La lecture directe reste à vérifier sur le routeur.

## Installation et mise à jour

1. Connecte-toi au dépôt privé dans Edge et ouvre [le code de Cudy SMS](https://github.com/oreaweb/cudy-sms/blob/main/Cudy-SMS.user.js?plain=1).
2. Utilise le bouton **Copy raw file** (deux carrés superposés) dans la barre du fichier GitHub. Évite le bouton **Raw**, qui peut déclencher une erreur 404 lors du téléchargement par Tampermonkey.
3. Dans Tampermonkey, ouvre le tableau de bord puis le script Cudy SMS ou, pour une première installation, crée un script avec **+**. Remplace tout le contenu de l’éditeur par le code copié et enregistre avec **Ctrl + S**.
4. Actualise la page du routeur. Vérifie la version indiquée en bas du panneau SMS.

La mise à jour est manuelle. Le lien en bas du panneau ouvre la version de la branche `main` dans Edge. Compare le champ `@version` à la version installée et répète les étapes 2 à 4 si nécessaire. Aucun jeton GitHub n’est requis dans le script.

## Lecture

1. Ouvre [le routeur](http://192.168.10.1/) et va dans **Cellulaire → Commande AT**.
2. Vide le champ de commande, clique sur **SMS → Associer**, puis désigne le champ et le bouton d’exécution AT. Vérifie le bouton avant de confirmer.
3. Utilise **Actualiser** ou active la lecture toutes les 60 secondes. L’onglet doit rester visible et le panneau ouvert.

Le script utilise `AT+CMGF=1` puis `AT+CMGL="ALL"`. La lecture concerne la mémoire sélectionnée et peut marquer les messages comme lus. Si la réponse ne peut pas être détectée, utilise **Lire par collage** avec la réponse complète du modem.

Le script conserve les sélecteurs des deux commandes de l’interface dans le stockage local du navigateur. Il ne sauvegarde pas les SMS et ne les transmet pas à GitHub. Il ne permet ni l’envoi ni la suppression.
