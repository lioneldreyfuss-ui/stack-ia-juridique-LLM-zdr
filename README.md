# Blueprint : assistant juridique avec AnythingLLM, MCP juridique et pseudonymisation

Ce dépôt décrit un stack de déploiement pour un cabinet ou un service juridique. Il s'adresse à l'intégrateur : il doit pouvoir monter l'ensemble rapidement, sans écrire de code.

Le stack tient en quatre briques :

| Brique | Rôle |
|---|---|
| **Wrapper de pseudonymisation** | Se place entre le clavier et AnythingLLM. Remplace les données identifiantes avant tout envoi, puis les remet dans la réponse. |
| **AnythingLLM** | Interface de chat, espaces de travail, agent. |
| **Fournisseur d'IA sous ZDR** | Modèle de langage, avec un contrat de non-rétention des données (Zero Data Retention). |
| **MCP juridique** | Serveur d'outils de recherche (jurisprudence, textes). Interchangeable. |

## 1. Architecture

```mermaid
flowchart LR
    U[Utilisateur] --> W[Wrapper de pseudonymisation]
    W -->|texte pseudonymisé| A[AnythingLLM]
    A -->|prompt| L[Fournisseur d'IA sous ZDR]
    A -->|requêtes de recherche| M[MCP juridique]
    L --> A
    A -->|réponse| W
    W -->|réponse avec les vrais noms| U
```

Principes :

- Les données identifiantes ne dépassent jamais le wrapper. AnythingLLM, le fournisseur d'IA et le MCP ne voient que du texte pseudonymisé.
- Le MCP ne reçoit que les arguments choisis par le modèle (mots-clés, identifiants). Il ne reçoit ni la conversation ni les documents.
- Deux espaces de travail séparent la recherche, qui appelle le MCP, de la rédaction, qui manipule les pièces.

## 2. Prérequis

- Une instance AnythingLLM (Desktop ou Docker).
- Une clé d'API chez un fournisseur d'IA, avec un accord **ZDR signé** (à vérifier contractuellement, pas seulement dans les paramètres du compte).
- L'URL du MCP juridique retenu.
- Le wrapper de pseudonymisation, installé sur le poste de l'utilisateur.

## 3. Déploiement

### 3.1 Fournisseur d'IA

Dans AnythingLLM, **Paramètres → Fournisseur LLM** : saisir le fournisseur sous ZDR, la clé d'API et le modèle.

### 3.2 Connexion du MCP

Ajouter un bloc dans le fichier `anythingllm_mcp_servers.json`, situé dans le dossier `storage/plugins` d'AnythingLLM :

```json
{
  "mcpServers": {
    "juridique": {
      "type": "streamable",
      "url": "https://URL-DU-MCP-JURIDIQUE",
      "anythingllm": {
        "suppressedTools": ["outil_inutile_1", "outil_inutile_2"]
      }
    }
  }
}
```

- Si le fichier contient déjà d'autres serveurs, n'ajouter que le nouveau bloc.
- `suppressedTools` désactive les outils dont vous n'avez pas besoin. Moins d'outils, c'est moins de tokens envoyés à chaque appel et moins de risques de mauvais choix du modèle.
- Ensuite : **Paramètres → Compétences de l'agent → Refresh**, puis vérifier que seuls les outils voulus restent actifs.

### 3.3 Wrapper de pseudonymisation

Installer le wrapper et le configurer pour qu'il se place entre l'utilisateur et la zone de saisie d'AnythingLLM. Sa configuration est propre à chaque déploiement et n'est pas décrite ici.

## 4. Espaces de travail

| Espace | Mode de chat | Documents | Usage |
|---|---|---|---|
| **Recherche juridique** | Agent | Aucun | Interroge le MCP. |
| **Rédaction** | Chat | Les pièces pseudonymisées | Rédige. Pas d'appel d'outil, sauf `@agent` explicite. |

Repères pour les utilisateurs :

- Nommer l'espace de recherche de façon explicite, par exemple « 🔎 Recherche juridique ».
- Dans l'espace de rédaction, ne pas utiliser `@agent`.
- Les résultats de recherche passent d'un espace à l'autre par copier-coller.

## 5. Prompt système de l'espace Recherche

À adapter au MCP retenu :

```text
Tu es un assistant de recherche juridique. Tu disposes d'outils de recherche
de jurisprudence et de textes.

RÈGLE DE CONFIDENTIALITÉ
Les requêtes envoyées aux outils ne doivent contenir que des notions
juridiques générales : qualification, fondement, mots-clés, numéro d'article,
identifiant de décision. Jamais de nom de personne, de société, d'adresse,
de date précise ni de fait propre à un dossier.

MÉTHODE
1. Reformule la question en mots-clés juridiques neutres.
2. Cherche, puis lis les décisions ou articles pertinents en entier
   avant de les citer. Un extrait de résultat ne suffit pas.
3. Ne cite que ce que tu as effectivement lu.
4. Si une source est hors sujet, ne la relis pas.
5. Après quelques recherches sans élément nouveau, arrête-toi et réponds.

RÉPONSE
Pour chaque source : juridiction, date, numéro, apport, et référence
permettant de la retrouver. Signale clairement ce que tu n'as pas pu vérifier.
```

## 6. Recette de validation

| # | Contrôle | Résultat attendu |
|---|---|---|
| 1 | Le MCP apparaît dans Compétences de l'agent. | Seuls les outils retenus sont actifs. |
| 2 | Question de recherche dans l'espace Recherche. | L'agent appelle les outils sans `@agent`. |
| 3 | Même question dans l'espace Rédaction. | Aucun appel d'outil. |
| 4 | Saisie d'un nom propre via le wrapper. | AnythingLLM reçoit un pseudonyme, jamais le nom réel. |
| 5 | Réponse du modèle contenant un pseudonyme. | Le wrapper restitue le nom réel à l'affichage. |
| 6 | Examen des appels faits au MCP. | Aucun nom, aucun fait de dossier dans les requêtes. |

## 7. Confidentialité et limites

- **ZDR** : engagement contractuel du fournisseur. À contrôler dans le contrat, et à documenter pour le client.
- **Pseudonymisation** : réduit le risque, ne l'annule pas. Une donnée indirectement identifiante (contexte, faits rares) peut subsister. Relire avant envoi sur les dossiers sensibles.
- **Prompt de confidentialité** : c'est une consigne au modèle, pas un verrou technique. AnythingLLM ne permet pas de valider un appel d'outil avant son envoi.
- **MCP tiers** : il reçoit les requêtes de recherche. Vérifier sa politique de journalisation.
- **Visibilité du MCP** : la liste des serveurs MCP vaut pour toute l'instance, donc le MCP est visible de tous les espaces. Seul le mode de chat les sépare.

## 8. Dépannage

| Symptôme | Piste |
|---|---|
| Le MCP n'apparaît pas | Vérifier le JSON, l'emplacement du fichier, puis faire Refresh. |
| L'agent n'appelle jamais les outils | Vérifier que l'espace est en mode Agent. |
| L'agent boucle sur des recherches | Resserrer le prompt système. |
| Trop de tokens en entrée | Désactiver davantage d'outils. |
| Pseudonymes visibles dans la réponse | Vérifier que le wrapper intercepte bien la réponse. |

## Licence

MIT
