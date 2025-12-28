Bien sûr ! Voici un **énoncé simple** pour un TP Terraform sur les templates et fonctions, **sans correction**.

---

### **TP : Génération dynamique d’un fichier de configuration Nginx avec Terraform**

#### **Objectif :**

Utiliser Terraform pour générer dynamiquement un fichier de configuration Nginx (`nginx.conf`) en utilisant :

* Un fichier template (`nginx.conf.tpl`)
* La fonction `templatefile()`
* Des variables Terraform

---

#### **Consignes :**

1. **Créer un fichier de template** nommé `nginx.conf.tpl` contenant les directives de base d’un serveur Nginx, avec des valeurs dynamiques pour :

   * le nom du serveur (`server_name`)
   * le port d’écoute (`listen`)

2. **Déclarer deux variables** dans Terraform :

   * Le nom du serveur
   * Le port d’écoute

3. **Utiliser la fonction `templatefile()`** dans Terraform pour générer le contenu du fichier de configuration à partir du template et des variables.

4. **Afficher le contenu généré** dans les outputs de Terraform.

---

#### **Contraintes :**

* Ne pas utiliser de provider cloud.
* L’organisation du projet et des fichiers est libre mais doit être claire.
* Aucune ressource réelle n’est déployée : l’objectif est uniquement la génération du contenu.

---

#### **Livrables attendus :**

* Le fichier de template Nginx
* Les fichiers de configuration Terraform nécessaires (`main.tf`, `variables.tf`, etc.)
* Un output affichant le contenu final généré

---

> **Bonus :** Ajoutez un troisième paramètre dynamique de votre choix dans la configuration Nginx.

---

Dis-moi si tu veux que je l’adapte à un autre contexte ou si tu veux d’autres idées de TPs !
