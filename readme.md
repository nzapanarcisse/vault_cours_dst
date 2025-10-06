# Maîtrise de HashiCorp Vault

<p align="center">
  <img src="https://www.vaultproject.io/img/logo-text.svg" alt="Vault Logo" width="400"/>
</p>

# Objectif Pédagogique

Cette formation sur HashiCorp Vault vise à fournir aux participants les compétences essentielles pour concevoir, déployer et gérer une infrastructure de gestion des secrets robuste et sécurisée. Dans un écosystème moderne où les applications sont dynamiques et distribuées, la centralisation et l'automatisation de l'accès aux secrets (mots de passe, clés d'API, certificats) sont primordiales.

Vous apprendrez à utiliser Vault comme une source unique de vérité pour tous vos secrets, à l'intégrer de manière native dans Kubernetes pour vos applications, et à tirer parti de ses fonctionnalités avancées comme la génération de secrets dynamiques et la gestion de certificats.

Cette formation s'adresse principalement aux ingénieurs DevOps, aux administrateurs Kubernetes, aux architectes Cloud et aux développeurs soucieux de la sécurité qui souhaitent implémenter les meilleures pratiques de gestion des secrets.

# Compétences Acquises

À l’issue de cette formation, les participants seront capables de :

- **Comprendre l'architecture de Vault :** Maîtriser les concepts de base (scellement, stockage, politiques, authentification) et le rôle de chaque composant.
- **Installer et configurer Vault sur Kubernetes :** Déployer un cluster Vault à haute disponibilité en utilisant Helm et le configurer pour un environnement de production (Auto-Unseal).
- **Gérer les secrets statiques et dynamiques :** Utiliser le moteur KV pour les secrets statiques et configurer des moteurs dynamiques (ex: base de données) pour générer des accès à la volée.
- **Intégrer Vault avec les applications Kubernetes :** Utiliser l'agent d'injection Vault pour fournir de manière transparente et sécurisée les secrets aux applications, sans les exposer dans les manifestes.
- **Mettre en place une PKI interne :** Configurer Vault pour agir comme une autorité de certification (CA) et générer dynamiquement des certificats TLS pour sécuriser les communications inter-services (mTLS).
- **Diagnostiquer et dépanner les problèmes courants** liés à la configuration et à l'intégration de Vault.

# Prérequis

Les participants doivent disposer des prérequis suivants :

- Des connaissances de base en Kubernetes (pods, services, déploiements, statefulsets, configmaps).
- Une compréhension des principes de base de la sécurité informatique.
- Une familiarité avec la ligne de commande et les concepts de base de l'administration système.

---

## a. Introduction : Le chaos des secrets

Dans toute infrastructure informatique, il existe une prolifération d'informations sensibles, ou "secrets" :

-   Identifiants de base de données
-   Clés d'API pour des services tiers (Stripe, SendGrid...)
-   Certificats TLS pour le HTTPS
-   Identifiants pour les services Cloud (AWS, Azure, GCP)

Le défi est que ces secrets se retrouvent souvent éparpillés, un phénomène connu sous le nom de **"Secret Sprawl"** :

-   Écrits en dur dans le code source.
-   Stockés dans des fichiers de configuration non chiffrés.
-   Placés dans des variables d'environnement sur les serveurs de CI/CD.
-   Partagés via des canaux de communication non sécurisés comme Slack ou par email.

Cette situation crée des failles de sécurité majeures. **HashiCorp Vault** a été créé pour résoudre ce problème en fournissant une plateforme unifiée pour gérer l'accès à tous les secrets de manière sécurisée, centralisée et contrôlée.

## b. Concepts Fondamentaux de Vault

Vault repose sur quelques concepts clés qu'il est essentiel de maîtriser.

-   **Serveur Vault :** Le processus central qui gère la logique, le stockage et l'accès aux secrets via une API HTTP.
-   **Backend de Stockage :** L'endroit où Vault persiste les données **chiffrées**. Vault lui-même ne stocke rien en clair. Il peut s'agir d'un système de fichiers, de Consul, d'Amazon S3, etc.
-   **Scellement / Descellement (Seal / Unseal) :** Au démarrage, Vault est "scellé". Il sait où sont ses données, mais pas comment les déchiffrer. Pour le rendre opérationnel, il faut le "desceller" en lui fournissant une clé de déchiffrement. Par défaut, cette clé est divisée en plusieurs fragments (clés de Shamir). Pour desceller Vault, un quorum de ces fragments est nécessaire. En production, ce processus est automatisé via un KMS Cloud (AWS KMS, Google KMS, etc.), c'est l'**Auto-Unseal**.
-   **Tout est un chemin (Everything is a Path) :** Comme sur un système de fichiers, on interagit avec Vault via des chemins. `secret/mon-app/config` pour un secret, `database/creds/mon-role` pour un identifiant dynamique, etc.
-   **Politiques (Policies) :** Le cœur du contrôle d'accès. Une politique est un ensemble de règles qui autorise ou interdit des actions (capabilities: `create`, `read`, `write`, `delete`...) sur des chemins (`path`).
-   **Authentification (Auth Methods) :** Comment un client (utilisateur ou machine) prouve son identité à Vault. En retour, il reçoit un **Token** auquel sont attachées des politiques. La méthode d'authentification `kubernetes` est cruciale pour les applications.
-   **Moteurs de Secrets (Secret Engines) :** Les "plugins" de Vault qui gèrent les secrets. Certains stockent des données (comme le moteur **KV**), d'autres en génèrent à la volée (comme les moteurs **Database** ou **PKI**).

## 1. Atelier : Déploiement de Vault sur Kubernetes

### Le Contexte

Notre mission est de déployer une instance de Vault de qualité production dans notre cluster Kubernetes. Nous utiliserons le Chart Helm officiel, qui est la méthode standard de l'industrie.

### La Solution : Déploiement via Helm

Le Chart Helm va créer pour nous tous les objets Kubernetes nécessaires.

1.  **Création du Namespace et ajout du Repo Helm**
    ```bash
    kubectl create namespace vault
    helm repo add hashicorp https://helm.releases.hashicorp.com
    helm repo update
    ```

2.  **Installation de Vault**
    Nous allons l'installer avec une configuration qui utilise un **StatefulSet**. C'est un choix crucial.

    **Pourquoi un StatefulSet plutôt qu'un Deployment ?**
    -   **Identité Réseau Stable :** Chaque pod Vault aura un nom DNS prévisible et stable (ex: `vault-0`, `vault-1`). C'est indispensable pour que les nœuds Vault puissent communiquer entre eux (clustering Raft).
    -   **Stockage Persistant Stable :** Chaque pod est lié à son propre volume de stockage persistant (PersistentVolumeClaim). Si `vault-0` redémarre, il se rattache à son volume existant, conservant ainsi son état.

    ```bash
    # Installation de Vault en mode HA (Haute Disponibilité)
    helm install vault hashicorp/vault --namespace vault \
      --set "server.ha.enabled=true" \
      --set "server.ha.replicas=3"
    ```

3.  **Initialisation et Descellement**
    Une fois les pods démarrés, nous devons initialiser Vault. Cela ne se fait qu'une seule fois dans la vie du cluster Vault.

    ```bash
    # Se connecter au premier pod Vault
    kubectl exec -n vault -it vault-0 -- /bin/sh

    # Initialiser Vault
    vault operator init
    ```

    Cette commande va retourner **5 Clés de Descellement (Unseal Keys)** et **1 Token Racine (Initial Root Token)**. **CES INFORMATIONS SONT EXTRÊMEMENT SENSIBLES. STOCKEZ-LES EN LIEU SÛR (ex: un gestionnaire de mots de passe).**

    Pour rendre le service opérationnel, nous devons le desceller en fournissant 3 des 5 clés :

    ```bash
    # Toujours dans le pod vault-0
    vault operator unseal <UNSEAL_KEY_1>
    vault operator unseal <UNSEAL_KEY_2>
    vault operator unseal <UNSEAL_KEY_3>
    ```

    Le leader est maintenant descellé. Les autres pods (`vault-1`, `vault-2`) se joindront au cluster et se descelleront automatiquement.

4.  **Accès à l'UI**
    Pour accéder à l'interface web, nous pouvons exposer le service via un `port-forward`.

    ```bash
    kubectl port-forward -n vault service/vault 8200:8200
    ```

    Ouvrez `http://127.0.0.1:8200` dans votre navigateur et connectez-vous avec le **Token Racine** initial.

## 2. Cas Pratique : Secrets Statiques pour une Application Web

### Le Contexte

Une application web a besoin d'une clé d'API pour se connecter à un service externe. L'équipe de développement a l'habitude de la mettre dans un fichier `config.yaml` versionné sur Git, ce qui est une faille de sécurité.

### La Solution : Moteur KV et Injection de Secrets

Nous allons stocker ce secret dans le moteur `kv` de Vault et l'injecter proprement dans le pod de l'application.

1.  **Activer le moteur KV et stocker le secret :**
    ```bash
    # Se connecter avec le token racine
    vault login <ROOT_TOKEN>

    # Activer le moteur KV (version 2)
    vault secrets enable -path=secret kv-v2

    # Stocker la clé d'API
    vault kv put secret/webapp/config api-key="ABC-123-DEF-456"
    ```

2.  **Configurer l'intégration Kubernetes :**
    Vault doit pouvoir vérifier les tokens des ServiceAccounts des pods qui lui parlent. C'est le rôle de la méthode d'authentification `kubernetes`.
    ```bash
    # Activer la méthode d'auth
    vault auth enable kubernetes

    # La configurer pour qu'elle puisse parler à l'API K8s
    vault write auth/kubernetes/config \
        kubernetes_host="https://kubernetes.default.svc" \
        # ... autres configurations de CA etc.
    ```

3.  **Créer une Politique et un Rôle :**
    Nous définissons une politique qui donne un accès en lecture au secret, et un rôle qui lie cette politique à un `ServiceAccount` Kubernetes.
    ```hcl
    # webapp-policy.hcl
    path "secret/data/webapp/config" {
      capabilities = ["read"]
    }
    ```
    ```bash
    vault policy write webapp-policy webapp-policy.hcl

    vault write auth/kubernetes/role/webapp-role \
        bound_service_account_names=webapp-sa \
        bound_service_account_namespaces=default \
        policies=webapp-policy \
        ttl=1h
    ```

4.  **Déployer l'application avec les annotations magiques :**
    Voici le secret de l'intégration. En ajoutant des annotations au manifeste de notre application, nous demandons à Vault d'injecter un conteneur "sidecar" qui s'occupera de tout.
    ```yaml
    apiVersion: v1
    kind: ServiceAccount
    metadata:
      name: webapp-sa
    ---
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: webapp
    spec:
      replicas: 1
      selector: ...
      template:
        metadata:
          labels:
            app: webapp
          annotations:
            vault.hashicorp.com/agent-inject: 'true'
            vault.hashicorp.com/role: 'webapp-role'
            vault.hashicorp.com/agent-inject-secret-apikey.txt: 'secret/data/webapp/config'
        spec:
          serviceAccountName: webapp-sa
          containers:
          - name: nginx
            image: nginx
            # ...
    ```
    Une fois ce pod déployé, l'agent Vault va automatiquement :
    - S'authentifier auprès de Vault en utilisant le token du `ServiceAccount` `webapp-sa`.
    - Obtenir un token Vault avec la politique `webapp-policy`.
    - Lire le secret et l'écrire dans `/vault/secrets/apikey.txt` à l'intérieur du conteneur Nginx.

    L'application n'a plus qu'à lire ce fichier local. Le secret n'a jamais transité en clair dans la configuration Kubernetes ou Git.

## 3. Concepts Avancés

### Dépannage (Troubleshooting)

L'intégration de Vault peut parfois échouer. Voici les problèmes les plus courants et comment les diagnostiquer, en s'inspirant de l'article de `devopscube`.

-   **Problème : L'injection de l'agent ne se produit pas.**
    -   **Symptôme :** Le pod de votre application n'a qu'un seul conteneur, le sidecar `vault-agent` est manquant.
    -   **Cause probable :** Le webhook d'injection n'est pas correctement configuré ou le pod n'a pas les bonnes annotations (`vault.hashicorp.com/agent-inject: 'true'`).
    -   **Diagnostic :** Vérifiez les logs du pod `vault-agent-injector`. Vérifiez les annotations de votre déploiement.

-   **Problème : Le pod applicatif est en `CrashLoopBackOff`.**
    -   **Symptôme :** Le pod redémarre en boucle.
    -   **Cause probable :** L'agent Vault ne parvient pas à s'authentifier ou à récupérer les secrets, et l'application principale crashe car elle ne trouve pas les fichiers de secrets attendus.
    -   **Diagnostic :**
        1.  Décrivez le pod (`kubectl describe pod <nom-du-pod>`) et regardez les événements.
        2.  Examinez les logs du conteneur `vault-agent` dans le pod en difficulté : `kubectl logs <nom-du-pod> -c vault-agent`.
        3.  Les erreurs courantes dans les logs sont "permission denied" (la politique est incorrecte ou le rôle n'est pas lié au bon ServiceAccount) ou des erreurs réseau (le pod ne peut pas joindre le service Vault).

-   **Problème : "permission denied" dans les logs de l'agent Vault.**
    -   **Symptôme :** L'agent s'authentifie mais ne peut pas lire le chemin du secret.
    -   **Cause probable :** La politique attachée au rôle Vault est trop restrictive.
    -   **Diagnostic :** Relisez attentivement la politique. Assurez-vous que le `path` est correct (n'oubliez pas `secret/data/...` pour KV v2) et que les `capabilities` incluent `["read"]`.

## 4. Conclusion

Félicitations ! Vous avez parcouru les étapes essentielles pour sécuriser une infrastructure Kubernetes avec HashiCorp Vault. Vous avez :

-   **Compris les concepts fondamentaux** qui font de Vault un outil si puissant.
-   **Déployé un cluster Vault** de manière standard et robuste avec Helm.
-   **Maîtrisé le workflow complet** pour fournir un secret statique à une application, de la création dans Vault à l'injection dans le pod, en respectant les meilleures pratiques de sécurité.
-   **Appris à diagnostiquer** les problèmes les plus courants.

Le voyage ne fait que commencer. Les cas pratiques sur les **secrets dynamiques** et la **PKI** que nous avons esquissés dans le plan initial sont les prochaines étapes logiques pour devenir un véritable expert Vault. Ces fonctionnalités décuplent la puissance de Vault en éliminant complètement la notion de secrets à longue durée de vie.

Vous détenez maintenant les clés pour construire des systèmes plus sûrs et plus automatisés. Le secret de la gestion des secrets, c'est de ne plus en avoir qui traînent !

## 5. Examen de Validation : Déployez et Réparez une Application

### Objectif

Déployer une application intentionnellement mal configurée, diagnostiquer le problème en utilisant les outils de Vault et Kubernetes, et corriger le problème en suivant la méthodologie GitOps (c'est-à-dire en modifiant la configuration, pas l'état en direct).

### Contexte

L'application est un simple client de base de données qui doit lire un mot de passe depuis Vault. Cependant, une erreur s'est glissée dans la configuration.

### Étapes à Réaliser

1.  **Préparation dans Vault :**
    -   Créez un secret dans Vault au chemin `secret/db/config` avec la valeur `password=SuperSecret123!`.
    -   Créez une politique `db-app-policy` qui autorise la lecture (`read`) de ce chemin.
    -   Créez un rôle d'authentification Kubernetes nommé `db-app-role` qui lie la politique `db-app-policy` au ServiceAccount `db-app-sa` dans le namespace `default`.

2.  **Déploiement de l'Application (avec erreur) :**
    -   Utilisez le manifeste YAML ci-dessous pour déployer l'application. Il contient une erreur.
    -   Appliquez ce manifeste à votre cluster.

    ```yaml
    apiVersion: v1
    kind: ServiceAccount
    metadata:
      name: db-app-sa
    ---
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: app-config
    data:
      check-secret.sh: |
        #!/bin/sh
        echo "Vérification du secret..."
        if [ -f /vault/secrets/db-password ]; then
          echo "Secret trouvé !"
          cat /vault/secrets/db-password
          sleep 3600
        else
          echo "Erreur : Secret non trouvé à /vault/secrets/db-password"
          exit 1
        fi
    ---
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: db-app-deployment
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: db-app
      template:
        metadata:
          labels:
            app: db-app
          annotations:
            vault.hashicorp.com/agent-inject: 'true'
            # Attention, il y a une erreur dans les deux lignes suivantes
            vault.hashicorp.com/role: 'db-app-role-WRONG'
            vault.hashicorp.com/agent-inject-secret-db-password: 'secret/data/db/config'
        spec:
          serviceAccountName: db-app-sa
          containers:
          - name: db-client
            image: alpine
            command: ["/bin/sh", "-c", "/config/check-secret.sh"]
            volumeMounts:
            - name: config-volume
              mountPath: /config
      volumes:
      - name: config-volume
        configMap:
          name: app-config
          defaultMode: 0777
    ```

3.  **Diagnostiquer et Corriger :**
    -   Observez le pod entrer en `CrashLoopBackOff`.
    -   **Votre mission :** Utilisez `kubectl logs <pod-name> -c vault-agent` pour trouver la cause de l'erreur. Vous devriez voir un message indiquant que le rôle Vault n'existe pas.
    -   Identifiez l'erreur dans l'annotation `vault.hashicorp.com/role` du manifeste.
    -   **Correction :**
        -   Modifiez le manifeste YAML local pour corriger le nom du rôle (`db-app-role-WRONG` -> `db-app-role`).
        -   Ré-appliquez le manifeste corrigé avec `kubectl apply -f <votre-fichier.yaml>`.
        -   Observez le nouveau pod démarrer correctement, et vérifiez ses logs (`kubectl logs <nouveau-pod> -c db-client`) qui doivent maintenant afficher "Secret trouvé !".