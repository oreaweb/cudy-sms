# Cudy SMS · LT400 EU V3.0

Lecteur local de SMS pour Tampermonkey dans Microsoft Edge. Version 0.2.1, testée en simulation. La lecture directe reste à vérifier sur le routeur.

## Installation et mise à jour

1. Dans le profil Edge où Tampermonkey est actif, connecte-toi au compte GitHub ayant accès au dépôt.
2. [Installer ou mettre à jour Cudy SMS](https://github.com/oreaweb/cudy-sms/raw/refs/heads/main/Cudy-SMS.user.js). Vérifie le nom et la version dans Tampermonkey avant de confirmer. Si tu as déjà installé la 0.2.0, fais cette opération une fois pour récupérer les liens de mise à jour.
3. Si Edge affiche le code ou télécharge le fichier, ouvre [le script](./Cudy-SMS.user.js) et copie le contenu brut. Dans le tableau de bord Tampermonkey, remplace le contenu du script existant ou crée un nouveau script, puis enregistre. Garde une seule copie active.

Les champs `@updateURL` et `@downloadURL` suivent la branche `main`. Les vérifications automatiques dépendent de l’accès de l’extension au dépôt privé. Si une vérification échoue, utilise le lien ci-dessus dans ta session GitHub. Ne colle aucun jeton dans le script. Pour une nouvelle version, incrémente `@version` en conservant le nom et le namespace.

## Lecture

1. Ouvre [le routeur](http://192.168.10.1/) et va dans **Cellulaire → Commande AT**.
2. Vide le champ de commande, clique sur **SMS → Associer**, puis désigne le champ et le bouton d’exécution AT. Vérifie le bouton avant de confirmer.
3. Utilise **Actualiser** ou active la lecture toutes les 60 secondes. L’onglet doit rester visible et le panneau ouvert.

Le script utilise `AT+CMGF=1` puis `AT+CMGL="ALL"`. La lecture concerne la mémoire sélectionnée et peut marquer les messages comme lus. Si la réponse ne peut pas être détectée, utilise **Lire par collage** avec la réponse complète du modem.

Le script conserve les sélecteurs des deux commandes de l’interface dans le stockage local du navigateur. Il ne sauvegarde pas les SMS et ne les transmet pas à GitHub. Il ne permet ni l’envoi ni la suppression.
