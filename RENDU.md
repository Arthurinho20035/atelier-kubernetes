# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** Baudry Samuel MONGOUE YAMKAM
**Groupe :** RS3

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > `kubectl get nodes` affiche **3 nœuds** :
   > - **`k3d-lab-server-0`** (`control-plane`) : c'est le nœud maître qui héberge les composants de contrôle (API Server, scheduler, controller-manager) et orchestre l'ensemble du cluster.
   > - **`k3d-lab-agent-0` et `k3d-lab-agent-1`** (`<none>`, soit *workers*) : ce sont les nœuds de travail chargés d'exécuter les pods applicatifs planifiés par le control-plane.

2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > `docker ps` affiche 4 conteneurs actifs sur la machine hôte (Codespace) : les 3 conteneurs basés sur l'image `rancher/k3s:v1.35.5-k3s1` (`k3d-lab-server-0`, `k3d-lab-agent-0`, `k3d-lab-agent-1`) ainsi qu'un conteneur proxy `k3d-lab-serverlb` (`ghcr.io/k3d-io/k3d-proxy:5.9.0`) servant de load balancer. Concrètement, dans k3d, un « nœud » Kubernetes est **un simple conteneur Docker** exécutant une instance légère de Kubernetes (`k3s`).

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > La commande `kubectl create deployment web --image=nginx` a créé 3 objets :
   > - un **`Deployment`** (`deployment.apps/web`) qui définit l'état désiré ;
   > - un **`ReplicaSet`** (`replicaset.apps/web-68d995574f`) généré par le Deployment pour maintenir le nombre de réplicas souhaité ;
   > - un **`Pod`** (`pod/web-68d995574f-jn4x9`) qui exécute le conteneur `nginx`.
   > *(Le `Service` `service/web` a quant à lui été créé ensuite via `kubectl expose`).*

4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Dès la suppression du pod `web-68d995574f-jn4x9` (`Terminating`), Kubernetes a immédiatement instancié un pod de remplacement avec un nouvel identifiant aléatoire (`web-68d995574f-n74jq`), passé à l'état `Running` en 6 secondes. Ce mécanisme d'auto-réparation repose sur la **boucle de réconciliation** : le contrôleur du `ReplicaSet` compare en continu l'état réel à l'état désiré (`1` réplica) et recrée un pod dès qu'un écart est détecté.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > **Non**, le message a disparu et la page par défaut *« Welcome to nginx! »* s'est affichée de nouveau. Le système de fichiers d'un conteneur est **éphémère** : lors de la recréation, Kubernetes repart de l'image `nginx` d'origine pour lancer un pod tout neuf (`web-68d995574f-xvcsf`), effaçant toute modification effectuée manuellement à l'intérieur du conteneur précédent.

6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Bien que lancé sur le Service (`svc/web`), `kubectl port-forward` établit en réalité un tunnel TCP direct vers **un pod cible spécifique** sélectionné derrière le Service. Lorsque ce pod est détruit, le tunnel réseau est coupé et le processus `port-forward` s'interrompt (`Exit 1`).

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > - **`kubectl create`** suit une approche **impérative** : on ordonne la création ponctuelle d'un objet. La commande échoue si l'objet existe déjà et ne conserve pas de trace déclarative pour les mises à jour futures.
   > - **`kubectl apply`** suit une approche **déclarative** (idempotente) : on décrit l'état cible dans des fichiers manifestes YAML. Kubernetes crée la ressource si elle est absente ou applique uniquement les différences nécessaires si elle existe déjà, permettant le suivi dans Git (GitOps).

8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le `selector` (ici `app: site`) permet au Service de cibler dynamiquement les pods devant recevoir le trafic réseau en filtrant leurs labels. S'il ne correspond à aucun pod, le Service est créé mais reste sans **Endpoints** (`<none>`), et toute requête adressée au Service échoue faute de pod backend joignable.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   > Les 3 réplicas ont été répartis sur chacun des 3 nœuds du cluster (`k3d-lab-agent-0`, `k3d-lab-server-0` et `k3d-lab-agent-1`).
   ```text
   NAME                    READY   STATUS    RESTARTS   AGE     IP          NODE               NOMINATED NODE   READINESS GATES
   site-5cc664db9c-2scmd   1/1     Running   0          4m5s    10.42.2.8   k3d-lab-agent-0    <none>           <none>
   site-5cc664db9c-4xb84   1/1     Running   0          4m24s   10.42.1.7   k3d-lab-server-0   <none>           <none>
   site-5cc664db9c-pgmvw   1/1     Running   0          4m13s   10.42.0.7   k3d-lab-agent-1    <none>           <none>

10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le nouveau pod (`site-fc576997-r6ww5`) est passé en statut **`ErrImagePull`** (puis `ImagePullBackOff`). La commande **`kubectl describe pod -l app=site`** (section `Events`) permet d'obtenir la cause exacte : le tag d'image `nginx:9.99` est introuvable sur Docker Hub.

11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > **Oui**, le site est resté accessible sans interruption de service. Avec la stratégie de déploiement **`RollingUpdate`**, Kubernetes ne termine pas les anciens pods fonctionnels (`1.28`) tant que le nouveau pod (`9.99`) n'a pas démarré avec succès (`Ready`). Le pod défectueux étant bloqué en `ErrImagePull`, les 3 anciens réplicas ont continué à répondre aux requêtes.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://super-duper-space-fiesta-vpr4w4479pqr2pw4j-8585.app.github.dev/

13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > **Oui**, Portainer et `kubectl` communiquent tous les deux avec le même composant central du control-plane : **l'API Server Kubernetes (`kube-apiserver`)**. Portainer agit comme un client graphique qui interroge l'API Server pour créer des ressources Kubernetes standards (`kind: Deployment`, `apiVersion: apps/v1`), auxquelles il ajoute simplement ses propres labels de métadonnées (`io.portainer.kubernetes...`).


## Bonus (facultatif)

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > **Bonus A (Ingress) :** Mise en place de l'Ingress Traefik sur le port `8081`. Contrairement au `port-forward`, l'Ingress s'appuie sur le Service et redirige dynamiquement le trafic vers les pods actifs : la suppression d'un pod n'interrompt plus l'accès au site.
    >
    > **Bonus B (Probes & ressources) :** Ajout de `resources` (`requests`/`limits`) et d'une `readinessProbe` HTTP sur `/` (port `80`). Si la probe pointe vers un chemin inexistant (`/nope`, code `404`), les pods passent en `0/1 Ready` et sont retirés des Endpoints du Service afin de ne recevoir aucun trafic tant qu'ils ne répondent pas `200 OK`.
    >
    > **Bonus C (Maintenance d'un nœud) :** Après `kubectl drain k3d-lab-agent-0`, les pods hébergés sur ce worker ont été évincés et recréés sur `k3d-lab-agent-1` et `k3d-lab-server-0`. Après `kubectl uncordon`, ils **ne reviennent pas** automatiquement : le nœud redevient simplement planifiable pour de futurs pods, car Kubernetes ne migre pas à chaud des pods déjà sains.
    >
    > **Bonus D (Namespaces) :** Création du namespace `prod` et déploiement d'une seconde instance isolée de l'application (`kubectl apply -n prod -f k8s/site/`), observable séparément dans Portainer.


---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
