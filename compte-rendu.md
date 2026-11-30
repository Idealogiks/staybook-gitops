# TP 2 : StayBook en production avec Argo CD : compte-rendu

### Question 1 : Comparez kind-config.yaml avec celui du TP 1. Qu'est-ce qui a été ajouté, et pourquoi la prod ne peut-elle pas réutiliser le NodePort 30081 de dev, alors qu'elle sera dans un autre namespace ?

Le TP2 ajoute un troisième port (8082, prod) aux deux du TP1 (8080 Argo CD, 8081 dev). Un
NodePort est ouvert sur le nœud entier, pas par namespace : deux Services de deux
namespaces différents ne peuvent pas partager le même NodePort. D'où 30080/30081/30082.

![Les 5 images StayBook chargées dans kind](images/q1-crictl-images.png)

### Question 2 : Tout ce que vous aviez configuré dans Argo CD au TP 1 a disparu avec le cluster : le dépôt, les deux Applications, leur politique de sync. Listez ce qui, dans votre configuration Argo CD, vivait dans le cluster et non dans Git. À la fin de ce TP, cette liste sera réduite à deux éléments : lesquels, à votre avis ?

Le dépôt déclaré (argocd repo add), les deux Application, leur politique de sync et les
AppProject ne vivaient que dans le cluster. À la fin du TP il ne restera que deux choses hors
de Git : le secret argocd-initial-admin-secret et la déclaration du dépôt (elle contient des
identifiants). Le reste est décrit dans argocd/ et recréé par kubectl apply -f argocd/root.yaml.

### Question 3 : La base ne mentionne aucun namespace. Pourquoi est-ce voulu ? Qui le fixera, et à quel moment ?

Une base Kustomize doit rester réutilisable par plusieurs environnements, donc elle ne fixe
aucun namespace. C'est l'overlay qui le fait (champ namespace: dans
overlays/dev|prod/kustomization.yaml), au moment où kustomize build est exécuté dessus.

### Question 4 : Comparez base/staybook/20-hotels-service.yaml avec sa version du TP 1 (apps/staybook/20-hotels-service.yaml, dans votre dépôt) : le bloc DB_PASSWORD a changé. Qu'est-ce qui a changé, et pourquoi était-ce indispensable avant la partie 3 ? Même question pour RAG_URL dans 30-gateway.yaml : notez la nouvelle valeur, on y reviendra en partie 2.

DB_PASSWORD passe d'un value: en clair à valueFrom.secretKeyRef vers le Secret
postgres-hotels. Indispensable avant la partie 3 car Sealed Secrets ne chiffre que des
Secret, pas une valeur en dur dans un Deployment.

RAG_URL vaut maintenant http://rag-service.concierge.svc.cluster.local:3003 : un FQDN
complet, car le concierge est dans son propre namespace (concierge), partagé entre dev et prod.

### Question 5 : Listez tout ce que diff montre entre dev et prod. Pour chaque différence, trouvez la ligne de overlays/prod/kustomization.yaml (ou du patch) qui la produit.

Le namespace: (produit par le champ du même nom en tête de chaque kustomization.yaml)
et le nodePort: (30081 vs 30082, produit par le patch front-nodeport.yaml propre à chaque
overlay).

### Question 6 : Dans le bloc images:, que désigne name: staybook-front ? Dans quel fichier de la base cette valeur apparaît-elle ? Si l'on ajoute newName: ghcr.io/<login>/staybook-front sous ce name, quelle ligne de quel manifest change ? (C'est ce que fera la CI en partie 4.)

C'est le nom d'image que Kustomize doit repérer dans la base, ici base/staybook/40-front.yaml:34
(image: staybook-front:v1). Ajouter newName: change cette ligne en
image: ghcr.io/<login>/staybook-front:v1. C'est ce que fait la CI en partie 4.

### Question 7 : Pourquoi ne pas avoir mis les deux StatefulSets PostgreSQL à 2 réplicas ? (Deux raisons : l'une concerne le volume, l'autre PostgreSQL lui-même.)

Le volume est en ReadWriteOnce : un seul pod peut l'écrire. Et deux instances Postgres
écrivant sur le même disque corrompraient les données ; une vraie HA demande de la
réplication, pas juste replicas: 2.

![Vérification des 4 réplicas en prod](images/q7-replicas-count.png)

### Question 8 : L'historique du TP 1 est toujours là, sous le nouveau commit. Pourquoi est-ce précieux pour un dépôt GitOps ? Citez une question qu'un auditeur pourrait poser et à laquelle git log répond.

Tout changement d'infra reste tracé et daté. Un auditeur pourrait demander « qui a mis des
mots de passe en clair, et quand ont-ils été retirés ? » : git log -p -- base/staybook/00-secrets.yaml
répond directement.

### Question 9 : Vous n'avez jamais dit à Argo CD « c'est du Kustomize ». Comment l'a-t-il su ? Vérifiez avec kubectl -n argocd get app staybook-dev -o jsonpath='{.status.sourceType}'. Que se passerait-il si kustomization.yaml n'existait pas dans overlays/dev ?

Argo CD détecte le type juste en trouvant un kustomization.yaml à la racine du path.
Sans ce fichier, il traiterait le dossier comme des manifests bruts (Directory) et appliquerait
tous les .yaml tels quels, ce qui casserait le déploiement.

### Question 10 : Posez une question au concierge sur http://localhost:8081. Que se passe-t-il ? Rapprochez-le de la valeur de RAG_URL notée à la question 4.

Le gateway appelle RAG_URL, mais le concierge n'est pas encore déployé. La requête
échoue, et le front reçoit une erreur HTML au lieu du JSON attendu, d'où
"Error occu..." is not valid JSON.

![Erreur JSON puis réponse du concierge une fois déployé](images/q10-concierge-chat.png)

### Question 11 : Ces deux Applications ont été créées par la CLI. Où vivent-elles ? Si le cluster disparaît, ou si un collègue doit en monter un identique, que faut-il retaper ? Formulez le problème que la partie 2 va résoudre.

Elles ne vivent que dans l'etcd du cluster, nulle part dans Git. Reconstruire demanderait de
retaper les deux commandes argocd app create avec tous leurs flags. La partie 2 règle ça en
décrivant ces Applications en YAML, dans Git.

### Question 12 : Dans 00-projects.yaml, pour chacun des trois projets, relevez : les dépôts autorisés, les namespaces de destination autorisés, les objets « cluster » autorisés. Pourquoi platform a-t-il besoin de */* alors que staybook-dev n'autorise que Namespace ? Pourquoi Namespace quand même ?

| Projet | Dépôts autorisés | Namespaces destination | Objets « cluster » autorisés |
|---|---|---|---|
| staybook-dev | staybook-gitops.git | staybook-dev | Namespace uniquement |
| staybook-prod | staybook-gitops.git | staybook-prod | Namespace uniquement |
| platform | staybook-gitops.git + bitnami.github.io/sealed-secrets | concierge, kube-system | */* |

platform a besoin de */* car Sealed Secrets installe une CRD et des ClusterRole.
staybook-dev/prod autorisent quand même Namespace car CreateNamespace=true exige
qu'Argo CD puisse créer ce namespace au premier sync.

### Question 13 : Pourquoi les AppProjects portent-ils sync-wave: "-1" ? Que se passerait-il si une Application était créée avant son projet ?

Ça garantit que les projets existent avant les Applications (vague 0). Sans ça, une
Application référençant un projet inexistant serait rejetée en erreur jusqu'à ce que le projet apparaisse.

### Question 14 : Chaque Application porte le finalizer resources-finalizer.argocd.argoproj.io. Cherchez ce qu'il fait. Rapprochez-le du prune: true de root : si vous supprimez argocd/apps/31-staybook-prod.yaml de Git, que se passe-t-il, en cascade ? Et sans finalizer ?

Ce finalizer force un cascading delete : supprimer l'Application supprime d'abord toutes ses
ressources dans le cluster, puis l'Application elle-même. En supprimant le fichier de Git avec
prune: true, tout le namespace staybook-prod serait nettoyé en cascade. Sans finalizer, ses
ressources resteraient orphelines, invisibles pour Argo CD.

### Question 15 : Les Applications staybook-dev et staybook-prod existaient déjà (créées en CLI, projet default). Qu'a fait Argo CD en trouvant les mêmes noms dans Git : erreur, doublon, ou autre chose ? Vérifiez leur projet maintenant.

Pas de doublon : Argo CD a repris en main les Applications existantes (même metadata.name)
et a mis à jour leur spec.project, de default à staybook-dev, sans recréation.

### Question 16 : kubectl apply a affiché un avertissement sur le finalizer (prefer a domain-qualified finalizer name). Que reproche Kubernetes à ce nom ? Est-ce bloquant ?

Kubernetes préfère un nom de finalizer sous forme <quelque-chose>/<domaine>. C'est
purement cosmétique, jamais bloquant.

### Question 17 : Faites le compte : pour reconstruire tout ce cluster à partir de zéro (Argo CD, 3 projets, 4 Applications, 3 namespaces applicatifs), combien de commandes faut-il ? Écrivez-les. Comparez avec votre réponse à la question 2.

- kind create cluster --config kind-config.yaml
- ./build-images.sh ../staybook-src v1
- kubectl apply -k argocd-install --server-side
- kubectl wait --for=condition=Ready pods --all -n argocd --timeout=300s
- argocd login localhost:8080 --username admin --plaintext --grpc-web
- argocd repo add https://github.com/<login>/staybook-gitops.git --username ... --password ...
- kubectl apply -f argocd/root.yaml

Sept commandes, contre deux longues commandes argocd app create sans aucune trace écrite
au TP1 (question 2).

![Les 4 Applications Synced/Healthy via argocd app list](images/q17-argocd-app-list.png)

### Question 18 : Décomposez rag-service.concierge.svc.cluster.local : que désigne chaque partie ? Vérifiez depuis un pod de dev que les deux formes ne sont pas équivalentes.

rag-service (Service), concierge (namespace), svc (type d'objet), cluster.local (domaine
DNS du cluster). Le nom court ne résout que dans le même namespace : depuis
staybook-dev, seul le FQDN complet fonctionne.

### Question 19 : Lisez HOTELS_URL dans base/concierge/20-rag-service.yaml : le concierge indexe les hôtels de prod. Si un développeur ajoute un hôtel dans la base de dev, le concierge de dev le connaîtra-t-il ? Est-ce un problème pour un environnement de dev ? Comment une entreprise règle-t-elle ce genre de question (indice : « service mutualisé », « plateforme ») ?

Non, le concierge pointe vers les hôtels de prod : un hôtel ajouté en dev reste invisible pour
lui. Ce n'est pas gênant pour du dev. C'est le modèle du service mutualisé/plateforme : une
équipe fournit une brique partagée (ici l'IA) plutôt que de dupliquer Ollama + Qdrant par environnement.

### Question 20 : Quel statut et quelle condition porte staybook-dev ? Recopiez le message. Les pods de dev ont-ils été touchés ? Qui a bloqué, et grâce à quel objet ?

Condition InvalidSpecError : « application destination server
'https://kubernetes.default.svc' and namespace 'staybook-prod' do not match any of the
allowed destinations in project 'staybook-dev' ». Sync et Health passent à Unknown, mais les
pods de dev ne bougent pas. C'est l'AppProject staybook-dev qui bloque (champ
destinations:). Réparation : git revert --no-edit HEAD && git push.

### Question 21 : Dans une entreprise, qui devrait avoir le droit de modifier argocd/apps/00-projects.yaml ? Cherchez CODEOWNERS et « branch protection » sur GitHub : comment protéger ce seul fichier sans bloquer les développeurs sur le reste du dépôt ?

L'équipe plateforme/SRE, pas les devs applicatifs. Sur GitHub : un CODEOWNERS qui associe
ce fichier à cette équipe, plus une branch protection sur main (« Require a pull request »,
« Require review from Code Owners »). Ça ne bloque que ce fichier, pas le reste du dépôt.

### Question 22 : Cette Application n'a pas de path : qu'y a-t-il à la place ? Où sont les values du chart ? Qui exécute Helm, et quand ? Que va renvoyer helm list -n kube-system une fois le contrôleur installé, et pourquoi ?

À la place de path: : chart: sealed-secrets + repoURL vers un dépôt de charts Helm, et
targetRevision donnant la version du chart. Les values sont inline dans
helm.valuesObject. C'est argocd-repo-server qui exécute helm template (pas
helm install) à chaque sync. helm list -n kube-system renvoie une liste vide : Argo CD ne
crée jamais de release Helm, juste des manifests qu'il gère lui-même.

![argocd app get root après activation de Sealed Secrets](images/q22-sealed-secrets-created.png)

### Question 23 : Le Secret sealed-secrets-key... : qui l'a créé, de quel type est-il, que contient-il ? Si ce cluster est perdu sans l'avoir sauvegardé, que deviennent les SealedSecrets commités dans Git ? Cherchez dans la documentation du projet comment on s'en prémunit.

Créé par le contrôleur sealed-secrets lui-même au premier démarrage. Type
kubernetes.io/tls, contenant une paire de clés RSA (publique/privée). Sans sauvegarde, tous
les SealedSecret deviennent indéchiffrables si le cluster est perdu. La doc recommande de
sauvegarder ce Secret hors du cluster pour pouvoir le réimporter (kubeseal --recovery-unseal).

### Question 24 : Par quel chemin kubeseal --fetch-cert a-t-il obtenu ce certificat (il n'a aucune option réseau) ? Ce certificat est-il secret ? Peut-on le commiter ? Pourquoi est-ce même utile pour vos collègues ?

Il passe par le kubeconfig et le proxy de service de l'API Kubernetes. Ce n'est pas un
secret, juste la moitié publique de la paire de clés : on peut le commiter. Utile aux collègues
car ils peuvent chiffrer des Secrets sans aucun accès au cluster.

### Question 25 : Que contient encryptedData ? Quelqu'un qui clone votre dépôt peut-il retrouver le mot de passe ? De quoi aurait-il besoin ?

Une valeur chiffrée en AES, la clé de session étant elle-même chiffrée en RSA (chiffrement
hybride). Impossible à déchiffrer sans la clé privée du contrôleur, qui ne quitte jamais le cluster.

![Contenu chiffré d'un SealedSecret (encryptedData)](images/q25-sealed-secret-yaml.png)

### Question 26 : Décrivez ce qu'Argo CD a fait du Secret postgres-hotels qu'il gérait jusque-là, et qui l'a recréé. À quoi sert l'ownerReference que vous venez d'afficher ? Vérifiez que les deux sites répondent toujours, puis forcez un redémarrage pour prouver que les nouveaux Secrets sont bons.

Argo CD a supprimé l'ancien Secret (prune), et c'est le contrôleur sealed-secrets qui en a
recréé un nouveau à partir du SealedSecret (ownerReferences[0] = SealedSecret/postgres-hotels).
Cette référence sert au garbage collection : supprimer le SealedSecret supprime
automatiquement le Secret en cascade.

![Les hôtels répondent toujours après redémarrage avec le nouveau Secret](images/q26-api-hotels.png)

### Question 27 : Les mots de passe n'ont pas changé. Si vous mettiez un autre POSTGRES_PASSWORD dans le SealedSecret de prod et poussiez, le mot de passe réel de PostgreSQL changerait-il ? (Indice : à quel moment PostgreSQL lit-il POSTGRES_PASSWORD ? Où sont ses données ?) Que faudrait-il faire pour changer vraiment un mot de passe ?

Non : PostgreSQL ne lit POSTGRES_PASSWORD qu'au tout premier démarrage, quand le
volume est vide. Une fois les données écrites, la variable n'a plus d'effet. Il faut changer le
mot de passe directement dans PostgreSQL (ALTER USER ... WITH PASSWORD), en plus de
mettre à jour le SealedSecret.

### Question 28 : Quel message obtenez-vous ? Expliquez-le : qu'est-ce qui entre dans le chiffrement, en plus de la valeur ? Cherchez --scope dans kubeseal --help : quels sont les deux autres modes et quand sont-ils justifiés ? Enfin : vous venez de faire un kubectl apply dans la prod. Argo CD a-t-il réagi ? Pourquoi ?

Message : no key could decrypt secret (a). En mode strict (par défaut), le namespace et le
nom du Secret font partie du chiffrement (AAD) : changer le namespace casse le déchiffrement.
--scope propose aussi namespace-wide (lie seulement le namespace) et cluster-wide
(ne lie rien, déchiffrable partout, à réserver aux secrets vraiment transversaux). Argo CD n'a
pas réagi : ce SealedSecret n'existait pas dans Git, donc il ne le gère pas (ressource orpheline).

### Question 29 : Placez chaque flèche dans CI ou CD. À quel moment un accès au cluster est-il nécessaire, et qui le détient ? GitHub Actions a-t-il besoin d'un kubeconfig ?

Un git push sur front/ déclenche GitHub Actions, qui construit l'image (CI), la pousse sur
ghcr.io (CI), puis commite le nouveau tag dans overlays/dev de staybook-gitops (toujours CI,
mais c'est ce commit qui amorce la suite). Argo CD prend alors le relais et déploie en dev
(CD). Pour la prod, c'est une pull request qui porte le même tag vers overlays/prod, et Argo
CD s'occupe là aussi du déploiement (CD). Un accès au cluster n'est nécessaire qu'à ce
dernier moment, et seul Argo CD le détient : GitHub Actions n'a besoin d'aucun kubeconfig,
il ne touche jamais le cluster.

![Le job CD du workflow GitHub Actions réussi](images/q29-ci-cd-job.png)

### Question 30 : Le workflow a deux jobs. Lequel est la CI, lequel est le CD ? Pourquoi le premier se contente-t-il du GITHUB_TOKEN automatique (permissions: packages: write) alors que le second a besoin d'un secret GITOPS_TOKEN ? Pourquoi construire pour deux plateformes (linux/amd64,linux/arm64) ?

build-push est la CI : le GITHUB_TOKEN auto-scopé au dépôt suffit pour pousser sur ghcr.io.
update-gitops déclenche la CD et doit écrire dans un autre dépôt (staybook-gitops), ce que
GITHUB_TOKEN ne permet pas, d'où GITOPS_TOKEN. Les deux plateformes rendent l'image
utilisable sur machines Intel/AMD comme ARM.

### Question 31 : Comparez ce token avec celui du TP 1 (Contents : Read-only, donné à Argo CD). Pourquoi deux tokens et pas un seul « qui fait tout » ? Si la CI est compromise, que peut faire l'attaquant, et que ne peut-il pas faire ?

Le token d'Argo CD est en lecture seule ; celui de la CI est en écriture mais limité à
staybook-gitops. C'est le principe du moindre privilège : si la CI est compromise, l'attaquant
peut committer dans staybook-gitops (limité, traçable), mais ne peut ni toucher à d'autres
repos ni accéder au cluster, puisqu'aucun kubeconfig n'y transite jamais.

### Question 32 : Si l'image restait privée, que verriez-vous côté cluster ? (Testez l'hypothèse avec kubectl -n staybook-dev get pods avant de changer la visibilité, si vous êtes rapide.) Pourquoi le site dev continue-t-il de répondre pendant ce temps ?

Les pods resteraient en ImagePullBackOff (pas d'identifiants pour ghcr.io). Le site continue
de répondre car le RollingUpdate garde l'ancien pod actif tant que le nouveau n'est pas Ready.

### Question 33 : Décrivez la chaîne complète entre votre git push et le nouveau titre sur 8081 : qui a fait quoi, dans quel dépôt, et comment l'image est-elle arrivée dans kind cette fois (comparez avec kind load du TP 1) ? Pourquoi 8082 n'a-t-il pas changé ?

git push sur staybook-src déclenche la CI (build + push sur ghcr.io), puis la CD commite
le nouveau tag dans overlays/dev de staybook-gitops. Argo CD détecte le commit et
resynchronise : Kubernetes tire l'image directement depuis ghcr.io, sans kind load manuel.
8082 (prod) ne change pas car seul overlays/dev a été modifié.

### Question 34 : Pourquoi une pull request pour prod et un commit direct pour dev ? Quels réglages GitHub rendraient ce circuit obligatoire (indice : question 21) ? Avec deux réplicas, le site prod est-il resté disponible pendant le déploiement ? Vérifiez dans rollout history.

En dev l'itération doit être rapide, d'où le commit auto. En prod chaque changement doit être
une décision humaine tracée, d'où la PR. Pour rendre ça obligatoire : branch protection sur
main avec PR requise et reviewers. Avec 2 réplicas et un RollingUpdate par défaut, le site
est resté disponible pendant le déploiement.

![La pull request de promotion en prod](images/q34-pr-promotion-prod.png)

![Le nouveau ReplicaSet à 2/2 pendant que l'ancien redescend à 0](images/q34-rollout-replicasets.png)

### Question 35 : Pourquoi -m 1 ? Comparez avec les deux rollbacks du TP 1 (question 33) : argocd app rollback et git revert. Lequel avez-vous le droit d'utiliser maintenant que la prod est en auto-sync, et pourquoi ?

-m 1 dit à git revert de revenir à l'état du premier parent du merge (main avant la PR).
argocd app rollback ne touche pas Git : avec la prod en auto-sync, il serait aussitôt annulé
par le self-heal. Seul git revert fonctionne, car il change la source de vérité elle-même.

![Retour à staybook-front:v1 après le git revert](images/q35-rollback.png)

Pour finir, le nettoyage :

kind delete cluster --name argocd-tp

Le token staybook-ci peut être révoqué si le TP n'est pas refait. Les dépôts
staybook-gitops, staybook-src et le package ghcr.io/<login>/staybook-front restent en
ligne comme trace du TP.
