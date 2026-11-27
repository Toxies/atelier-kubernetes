# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**BATARD PLAZA - Esteban**
**Groupe : RS1**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > Il y a trois noeuds avec un serveur et deux agents.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > La commande docker ps permet d'afficher les conteneurs actuellement en cours d'exécution. Un noeud dans k3d est un conteneur docker qui exécute des composants d'une distribution plus légère que Kubernetes.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > La commande kubectl create deployment crée principalement :
- Un Deployment : définit et gère le déploiement de l'application.
- Un ReplicaSet : garantit le nombre de réplicas souhaité.
- Un Pod : héberge concrètement le conteneur de l'application.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Après la suppression du pod, Kubernetes en a automatiquement créé un nouveau avec un nom différent. Le ReplicaSet associé au Deployment détecte la disparition du pod et en recrée un pour maintenir le nombre de réplicas souhaité. C'est le mécanisme d'auto-réparation de Kubernetes.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non car la modification a été effectuée directement dans le conteneur du pod et n'était pas enregistrée dans l'image Docker ni dans un volume persistant.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Parce qu'il était directement lié au pod donc sa suppression ne permet pas de maintenir le port forward.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > Create permet la création et apply permet la mise à jour.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le selector permet au Service d'identifier les pods auxquels il doit transmettre le trafic grâce à leurs labels

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
```
Les trois réplicas ont été répartis sur les trois nœuds du cluster : k3d-lab-agent-1, k3d-lab-agent-0 et k3d-lab-server-0. Kubernetes a automatiquement réparti les pods entre les nœuds disponibles grâce à son ordonnanceur (Scheduler).

Répartition observée :
- k3d-lab-agent-1 : 1 pod
- k3d-lab-agent-0 : 1 pod
- k3d-lab-server-0 : 1 pod

NAME                   READY   STATUS    RESTARTS   AGE     IP          NODE              NOMINATED NODE   READINESS GATES
site-75775484b-mm2x2   1/1     Running   0          3m39s   10.42.0.6   k3d-lab-agent-1   <none>           <none>
web-68d995574f-f9tgp   1/1     Running   0          23m     10.42.2.7   k3d-lab-agent-0   <none>           <none>
site-75775484b-j5c9k   0/1     Pending   0          0s      <none>      <none>            <none>           <none>
site-75775484b-j5c9k   0/1     Pending   0          0s      <none>      k3d-lab-agent-0   <none>           <none>
site-75775484b-8b4wq   0/1     Pending   0          0s      <none>      <none>            <none>           <none>
site-75775484b-8b4wq   0/1     Pending   0          0s      <none>      k3d-lab-server-0   <none>           <none>
```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le nouveau pod passe en statut ErrImagePull, puis ImagePullBackOff. Cela signifie que Kubernetes ne parvient pas à télécharger la version nginx demandée car cette version n'existe pas. La commande kubectl describe pod permet de consulter les événements et d'identifier précisément l'erreur de récupération de l'image.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui, le site reste accessible grâce à la stratégie de mise à jour progressive. Kubernetes conserve les anciens pods fonctionnels pendant qu'il tente de démarrer les nouveaux. Le Service continue donc de diriger les requêtes vers les pods disponibles, évitant ainsi une interruption du service.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://literate-giggle-r447vw444rg6f5g45-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Non, le Deployment créé depuis Portainer n'est pas fondamentalement différent de ceux créés avec kubectl. Dans les deux cas, Portainer et la ligne de commande utilisent l'API Kubernetes pour créer les ressources. Le Deployment possède les mêmes caractéristiques : nombre de réplicas, sélecteurs, labels et configuration des conteneurs. Seule la méthode de création diffère : interface graphique avec Portainer ou commandes dans le terminal.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
