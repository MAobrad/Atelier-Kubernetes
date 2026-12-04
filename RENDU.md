# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom : Killian Poulain - Obradovic Marko
**Groupe : I2-APP-RS3

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   >Il y en a trois dont un contrôle plane et deux workers
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >La liste de conteneujrs docker actifs sur la machine hote, ici on peut voir 3 conteneurs. Dans k3d, un noeud est un simple conteneurs docker qui exécute k3s

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >On à : pod/web-68d995574f-sqnnh, service/web, deployment.apps/web et replicaset.apps/web-68d995574f.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >On a supprimer le pod et kubernetes en à recréé un directement pour maintenir le service disponible car on a pas créé un pod isolé mais un objet de deployement configurer par défault avec un état désiré de 1 répliqueur et le controller kubernetes surveille l'état réel du cluster et puisqu'il a vu 0 au lieu de 1 il à recréé un pod.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >Non, le message n'a pas survécu, car le système d'un conteneur est éphémère. Le nouveau pod redémarre à partir de l'image ngix d'origine sans les modifications apportées plutôt.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Le port-forward ne bascule pas automatiquement vers le nouveau pod de remplacement.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >La première commande sert à créer le pod et la deuxième sert à appliquer les changements 
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Il indique au service quels pod doivent recevoir le trafic réseau en ciblant leurs labels. S'il ne correspond pas, le service est créé sans erreur, mais sa liste de cible reste vide, toute tentative échoue directement.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   Il sont réparties automatiquement par le sheduler de kubernetes sur le noeud du cluster 
   
   ```
NAME                    READY   STATUS    RESTARTS   AGE     IP          NODE              NOMINATED NODE   READINESS GATES
site-65c48d5ccd-fgplc   1/1     Running   0          5m10s   10.42.2.6   k3d-lab-agent-1   <none>           <none>
web-68d995574f-jq7pv    1/1     Running   0          27m     10.42.1.5   k3d-lab-agent-0   <none>           <none>
site-65c48d5ccd-mq7bs   0/1     Pending   0          0s      <none>      <none>            <none>           <none>
site-65c48d5ccd-kng4t   0/1     Pending   0          0s      <none>      <none>            <none>           <none>
site-65c48d5ccd-mq7bs   0/1     Pending   0          0s      <none>      k3d-lab-server-0   <none>           <none>
site-65c48d5ccd-kng4t   0/1     Pending   0          0s      <none>      k3d-lab-agent-0    <none>           <none>
site-65c48d5ccd-kng4t   0/1     ContainerCreating   0          0s      <none>      k3d-lab-agent-0    <none>           <none>
site-65c48d5ccd-mq7bs   0/1     ContainerCreating   0          0s      <none>      k3d-lab-server-0   <none>           <none>
site-65c48d5ccd-mq7bs   1/1     Running             0          1s      10.42.0.8   k3d-lab-server-0   <none>           <none>
site-65c48d5ccd-kng4t   1/1     Running             0          6s      10.42.1.6   k3d-lab-agent-0    <none>           <none>
site-85bb8c5b97-fpmsz   0/1     Pending             0          0s      <none>      <none>             <none>           <none>
site-85bb8c5b97-fpmsz   0/1     Pending             0          0s      <none>      k3d-lab-server-0   <none>           <none>
site-85bb8c5b97-fpmsz   0/1     ContainerCreating   0          0s      <none>      k3d-lab-server-0   <none>           <none>
site-85bb8c5b97-fpmsz   1/1     Running             0          5s      10.42.0.9   k3d-lab-server-0   <none>           <none>
site-65c48d5ccd-mq7bs   1/1     Terminating         0          39s     10.42.0.8   k3d-lab-server-0   <none>           <none>
site-65c48d5ccd-mq7bs   1/1     Terminating         0          39s     10.42.0.8   k3d-lab-server-0   <none>           <none>
site-85bb8c5b97-55bjp   0/1     Pending             0          0s      <none>      <none>             <none>           <none>
site-85bb8c5b97-55bjp   0/1     Pending             0          0s      <none>      k3d-lab-agent-1    <none>           <none>
site-85bb8c5b97-55bjp   0/1     ContainerCreating   0          1s      <none>      k3d-lab-agent-1    <none>           <none>
site-65c48d5ccd-mq7bs   0/1     Completed           0          42s     10.42.0.8   k3d-lab-server-0   <none>           <none>
site-65c48d5ccd-mq7bs   0/1     Completed           0          43s     10.42.0.8   k3d-lab-server-0   <none>           <none>
site-65c48d5ccd-mq7bs   0/1     Completed           0          43s     10.42.0.8   k3d-lab-server-0   <none>           <none>
site-85bb8c5b97-55bjp   1/1     Running             0          9s      10.42.2.7   k3d-lab-agent-1    <none>           <none>
site-65c48d5ccd-fgplc   1/1     Terminating         0          6m29s   10.42.2.6   k3d-lab-agent-1    <none>           <none>
site-65c48d5ccd-fgplc   1/1     Terminating         0          6m29s   10.42.2.6   k3d-lab-agent-1    <none>           <none>
site-85bb8c5b97-c229t   0/1     Pending             0          0s      <none>      <none>             <none>           <none>
site-85bb8c5b97-c229t   0/1     Pending             0          0s      <none>      k3d-lab-agent-0    <none>           <none>
site-85bb8c5b97-c229t   0/1     ContainerCreating   0          2s      <none>      k3d-lab-agent-0    <none>           <none>
site-65c48d5ccd-fgplc   0/1     Completed           0          6m31s   10.42.2.6   k3d-lab-agent-1    <none>           <none>
site-65c48d5ccd-fgplc   0/1     Completed           0          6m32s   10.42.2.6   k3d-lab-agent-1    <none>           <none>
site-65c48d5ccd-fgplc   0/1     Completed           0          6m32s   10.42.2.6   k3d-lab-agent-1    <none>           <none>
site-85bb8c5b97-c229t   1/1     Running             0          8s      10.42.1.7   k3d-lab-agent-0    <none>           <none>
site-65c48d5ccd-kng4t   1/1     Terminating         0          56s     10.42.1.6   k3d-lab-agent-0    <none>           <none>
site-65c48d5ccd-kng4t   1/1     Terminating         0          56s     10.42.1.6   k3d-lab-agent-0    <none>           <none>
site-65c48d5ccd-kng4t   0/1     Completed           0          58s     10.42.1.6   k3d-lab-agent-0    <none>           <none>
site-65c48d5ccd-kng4t   0/1     Completed           0          59s     10.42.1.6   k3d-lab-agent-0    <none>           <none>
site-65c48d5ccd-kng4t   0/1     Completed           0          59s     10.42.1.6   k3d-lab-agent-0    <none>           <none>
site-75b4d7f545-zsmg8   0/1     Pending             0          0s      <none>      <none>             <none>           <none>
site-75b4d7f545-zsmg8   0/1     Pending             0          0s      <none>      k3d-lab-server-0   <none>           <none>
site-75b4d7f545-zsmg8   0/1     ContainerCreating   0          0s      <none>      k3d-lab-server-0   <none>           <none>
site-75b4d7f545-zsmg8   0/1     ErrImagePull        0          1s      10.42.0.10   k3d-lab-server-0   <none>           <none>
site-75b4d7f545-zsmg8   0/1     ImagePullBackOff    0          15s     10.42.0.10   k3d-lab-server-0   <none>           <none>
site-75b4d7f545-zsmg8   0/1     ErrImagePull        0          27s     10.42.0.10   k3d-lab-server-0   <none>           <none>
site-75b4d7f545-zsmg8   0/1     Terminating         0          39s     10.42.0.10   k3d-lab-server-0   <none>           <none>
site-75b4d7f545-zsmg8   0/1     Terminating         0          39s     10.42.0.10   k3d-lab-server-0   <none>           <none>
site-75b4d7f545-zsmg8   0/1     Terminating         0          39s     10.42.0.10   k3d-lab-server-0   <none>           <none>
site-75b4d7f545-zsmg8   0/1     ContainerStatusUnknown   0          39s     10.42.0.10   k3d-lab-server-0   <none>           <none>
site-75b4d7f545-zsmg8   0/1     ContainerStatusUnknown   0          39s     10.42.0.10   k3d-lab-server-0   <none>           <none>
site-75b4d7f545-zsmg8   0/1     ContainerStatusUnknown   0          39s     10.42.0.10   k3d-lab-server-0   <none>           <none>
   ```
``` 
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > ErrImagePull immédiatement lors de l'échec puis ImagePullBackOff. Kubectl describe pod <nom-du-pod-en-erreur> .

11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Le site restait totalement accessible sans aucune coupure. Grâce à la stratégie de mise à jour RollingUpdate du Deployment.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >https://improved-space-orbit-x5599xr5vqpxcvg6p-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >oui, ils communiquent exactement avec le même composant, l'api server de kubernetes, il est hebergé sur le noeud control-plane

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
