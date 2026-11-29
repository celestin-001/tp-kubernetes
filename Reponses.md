# Réponses au TP Kubernetes

## 1. Architecture

1. Le control plane pilote le cluster et décide de l’état souhaité.
2. Le nœud est la machine qui exécute les Pods. Un Pod héberge un ou plusieurs conteneurs.
3. Le ReplicaSet maintient le nombre de Pods demandé par le Deployment.
4. Le conteneur exécute l’application ; le Pod est l’unité qui l’héberge.
5. Minikube n’a qu’un nœud : s’il tombe, tous les Pods deviennent indisponibles.

Schéma simplifié :

```text
kubectl --> API du control plane
|
Nœud Minikube
|-- Pod Nginx
|-- Pod Nginx
Service
|
Utilisateur
```

Le control plane pilote le cluster, le nœud exécute les Pods et le Service les rend accessibles. J’ai observé un nœud `Ready` et deux Pods `Running`.

## 2. Déployer une application web

1. Le Deployment décrit l’application ; le ReplicaSet maintient ses Pods.
2. Les IP des Pods peuvent changer. Le Service garde une adresse stable.
3. `ClusterIP` est accessible dans le cluster, `NodePort` via un port du nœud, et `LoadBalancer` via un répartiteur externe.
4. La readiness décide si le Pod reçoit du trafic. La liveness vérifie s’il faut redémarrer le conteneur.
5. Une limite mémoire trop basse peut arrêter le conteneur (`OOMKilled`).

**Namespace :** il sépare les ressources de différents projets ou équipes.

**ConfigMap :** elle permet de modifier la page sans reconstruire l’image. Ici, il faut redémarrer le Deployment après le changement.

Après le redémarrage, la page affichait bien le titre « Version 2 ».

## 3. Résilience et auto-rétablissement

1. Le ReplicaSet voit qu’il manque un Pod et en crée un autre.
2. Un Pod supprimé est remplacé. Si le processus s’arrête, Kubernetes peut redémarrer le conteneur dans le même Pod.
3. Un conteneur peut redémarrer sans que le cluster soit en panne.
4. Si l’unique nœud tombe, l’application devient indisponible.
5. Plusieurs Pods sur un seul nœud ne protègent pas contre la panne de ce nœud.

## 4. Mise à l’échelle et découverte de services

1. En manuel, on choisit le nombre de Pods ; l’autoscaling l’ajuste selon la charge. J’ai testé 2, 4, puis 1 réplica.
2. Le HPA augmente ou réduit automatiquement le nombre de Pods.
3. Il lui faut des métriques CPU et des demandes de ressources pour prendre ses décisions.
4. Si le nœud tombe, les quatre Pods deviennent indisponibles.

## 5. Mise à jour et retour arrière

1. `RollingUpdate` remplace les anciens Pods progressivement.
2. Une mise à jour peut échouer ou manquer de ressources, donc la disponibilité n’est pas garantie.
3. `rollout undo` revient à une ancienne révision du Deployment. Après le test, l’image est revenue à `nginx:stable-alpine`.
4. Il faut versionner les configurations. Les changements de base de données doivent être préparés séparément car ils peuvent être difficiles à annuler.

## 6. Diagnostic et dépannage

Pour chaque incident, noter l’état observé, sa cause et la correction.

### Incident A — Image introuvable

- **État observé :** `ErrImagePull`, puis `ImagePullBackOff`.
- **Cause :** l’événement indiquait que l’image n’existait pas (`not found`).
- **Correction :** remettre `nginx:stable-alpine` ; les deux Pods sont redevenus prêts.

### Incident B — Service inaccessible

- Le sélecteur incorrect a vidé les endpoints du Service.
- Les Pods sont restés `Running` : le problème concernait seulement le Service.
- **Correction :** remettre le sélecteur `app: web` ; les adresses des Pods sont revenues dans l’EndpointSlice.

### Incident C — Sonde incorrecte

- La readiness incorrecte a laissé un Pod `Running` mais non prêt (`0/1`).
- La liveness, elle, déclenche le redémarrage du conteneur après plusieurs échecs.
- Si tous les Pods échouent à la readiness, le Service n’a plus de Pod prêt à utiliser.
- **Correction :** remettre la route `/` ; les Pods sont redevenus prêts.

Après les expériences, il faut restaurer les manifestes avec l’image valide, le sélecteur `app: web` et les sondes fonctionnelles.

## 7. Mini-projet et limites de l’environnement

Les manifestes du TP illustrent les principaux éléments demandés : un namespace, un Deployment à plusieurs réplicas, un Service, des probes et des limites de ressources. Les commandes `kubectl scale`, `kubectl delete pod`, `kubectl set image` et `kubectl rollout undo` permettent d’expérimenter la mise à l’échelle, le remplacement et le retour arrière.

Un cluster local Minikube est pratique pour apprendre et tester, mais il ne reproduit pas toute une infrastructure de production. Il peut n’avoir qu’un seul nœud, peu de ressources et aucun répartiteur de charge externe. En production, il faut aussi surveiller l’application, sécuriser les accès et les secrets, sauvegarder les données, tester les mises à jour et prévoir les pannes de machines ou de services externes.

## 8. Conclusion

Docker permet de construire et d’exécuter des conteneurs. Kubernetes ajoute une gestion déclarative et coordonnée de ces conteneurs : il maintient le nombre de réplicas demandé, remplace certains Pods en panne, fournit des adresses stables avec les Services, et aide à faire évoluer ou mettre à jour l’application.

Kubernetes ne garantit pas à lui seul une application fiable. En production, il faut configurer correctement les sondes et les ressources, surveiller les services, protéger et sauvegarder les données, contrôler les versions et tester les mises à jour. Il faut aussi plusieurs nœuds bien configurés pour mieux résister à une panne de machine.
