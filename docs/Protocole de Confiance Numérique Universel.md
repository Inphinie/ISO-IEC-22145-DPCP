# **PROPOSITION DE NORME INTERNATIONALE ISO/IEC 22145 : PROTOCOLE DE PROVENANCE DÉCENTRALISÉE ET DE CONSENSUS (DPCP)**

## **Résumé Exécutif**

L'écosystème mondial de l'information traverse une crise existentielle sans précédent. La démocratisation des outils de génération de contenu par intelligence artificielle (IA), combinée à la vitesse de propagation des réseaux sociaux, a créé un environnement où la distinction entre fait avéré, manipulation subtile et fabrication totale est devenue techniquement et cognitivement impossible pour l'utilisateur moyen. Les mécanismes actuels de modération, centralisés au sein de plateformes privées ou d'organismes de vérification des faits (fact-checking) isolés, sont structurellement incapables de passer à l'échelle face au volume de données générées. Ils souffrent en outre d'un déficit de confiance inhérent, étant souvent perçus comme des arbitres partiaux de la vérité.

Ce rapport présente la conceptualisation exhaustive d'une nouvelle norme internationale, **ISO/IEC 22145**, et de son implémentation technique, le **Protocole de Provenance Décentralisée et de Consensus (DPCP)**. Ce cadre normatif ne vise pas à censurer l'information, mais à doter le Web d'une "Couche de Confiance" (Trust Layer) universelle, interopérable et mathématiquement vérifiable.

L'architecture proposée repose sur quatre phases interdépendantes, conçues pour restaurer l'intégrité de l'information numérique :

1. **Phase 1 : La Signature Cryptographique (La Provenance).** Une extension universelle du standard C2PA (ISO 22144\) qui lie cryptographiquement tout contenu (texte, image, données IoT) à son créateur via des identifiants décentralisés (DIDs), éliminant l'anonymat de la source sans compromettre la vie privée grâce aux preuves à divulgation nulle de connaissance (Zero-Knowledge Proofs).  
2. **Phase 2 : La Triangulation des Sources (Le Consensus Géométrique).** Un mécanisme novateur de validation par fusion de données multi-sources. Il utilise la vectorisation sémantique pour calculer la cohérence géométrique des allégations provenant d'acteurs indépendants, transformant la vérification des faits en un problème mathématique de convergence vectorielle.  
3. **Phase 3 : Le Web de Confiance (Reputation Stake).** L'application des principes de la "Preuve d'Enjeu" (Proof of Stake) à la véracité. Ce modèle économique et réputationnel introduit un "Score de Cohérence" dynamique, régi par des algorithmes de confiance distribuée (type EigenTrust), où chaque entité engage sa réputation sur la validité de ses assertions.  
4. **Phase 4 : L'Interface Utilisateur (Le "Reality Overlay").** Une standardisation de la présentation visuelle de la confiance, intégrant un système de feux tricolores (Vert/Orange/Rouge) directement dans le navigateur via les API de Credentials Numériques du W3C, offrant une lecture immédiate et intuitive de la fiabilité du contenu.

Ce document détaille les spécifications techniques, les modèles mathématiques, les structures de données JSON-LD et les implications éthiques de cette infrastructure critique pour le 21ème siècle.

## ---

**1\. Introduction et Contexte Normatif**

### **1.1 La Crise de la Vérité Numérique et l'Échec du Web 2.0**

L'architecture originelle du World Wide Web, reposant sur les protocoles TCP/IP et HTTP, a été conçue pour la résilience de la transmission des données, et non pour la validation de leur contenu. Un paquet de données contenant un mensonge transite avec la même efficacité qu'un paquet contenant une vérité scientifique. Cette neutralité agnostique, jadis une force, est devenue une vulnérabilité critique. Le coût marginal de production de la désinformation est tombé à zéro, créant ce que les chercheurs appellent le "Dividende du Menteur" : dans un environnement saturé de bruit synthétique, même la vérité documentée devient suspecte.1

Les tentatives actuelles de régulation, telles que le Digital Services Act (DSA) européen ou les initiatives de labellisation des plateformes, tentent de traiter le symptôme (le contenu) plutôt que la cause racine (l'absence de traçabilité et de consensus vérifiable). ISO/IEC 22145 propose un changement de paradigme : passer d'un modèle de "Vérité par Autorité" (centralisé) à un modèle de "Vérité par Provenance et Consensus" (décentralisé).

### **1.2 Paysage Normatif Actuel et Analyse des Écarts**

Le développement de la norme ISO/IEC 22145 ne se fait pas *ex nihilo*. Il s'appuie sur et étend plusieurs initiatives existantes, comblant les lacunes critiques qui empêchent leur adoption universelle.

* **ISO/IEC 22144 (C2PA) :** Ce standard émergent fournit une excellente base pour la liaison cryptographique des métadonnées aux fichiers médias. Cependant, il est principalement orienté vers les médias visuels (images/vidéos) et la détection des modifications post-production (Photoshop, Deepfakes). Il manque de mécanismes natifs pour traiter les assertions sémantiques textuelles, les données de capteurs IoT, et surtout, il ne propose aucun mécanisme de consensus pour résoudre les conflits entre deux manifestes valides mais contradictoires.3  
* **W3C Verifiable Credentials (VC) & Decentralized Identifiers (DID) :** Ces standards offrent une gestion de l'identité souveraine et vérifiable. Cependant, ils sont agnostiques quant à la véracité des *claims* (réclamations) contenus dans les identifiants. Ils prouvent "qui vous êtes", mais pas "si ce que vous dites est vrai".5  
* **Algorithmes de Découverte de la Vérité (Truth Discovery) :** La littérature académique regorge de modèles mathématiques pour l'estimation de la fiabilité des sources dans des environnements bruyants (Data Fusion). Ces modèles restent théoriques et n'ont jamais été standardisés dans un protocole de communication web.8

ISO/IEC 22145 fusionne ces trois domaines — cryptographie de provenance, identité décentralisée et fusion de données algorithmique — en une stack protocolaire unique.

### **1.3 Terminologie et Définitions**

* **Asset (Actif) :** Tout objet numérique (texte, image, son, donnée de capteur) sujet à une assertion de vérité.  
* **Manifeste de Provenance (Provenance Manifest) :** Structure de données cryptographique contenant l'historique de création et les assertions liées à un actif.  
* **Consensus Géométrique :** Processus de validation basé sur la proximité vectorielle des assertions sémantiques dans un espace multidimensionnel.  
* **Enjeu de Réputation (Reputation Stake) :** Valeur numérique dynamique représentant la crédibilité accumulée d'une entité, mise en jeu lors de la signature d'une assertion.  
* **Reality Overlay (Calque de Réalité) :** Interface utilisateur client (navigateur/OS) visualisant l'état de validation DPCP.

## ---

**2\. Phase 1 : La Signature Cryptographique (La Provenance Universelle)**

La première étape pour établir la vérité est de supprimer l'anonymat de la source et de garantir l'intégrité du message. Le concept central ici est que **tout contenu prétendant être un "fait" doit être signé à la source**. Sans cette signature, le contenu est considéré comme du "bruit" non vérifiable.

### **2.1 Extension de l'Architecture C2PA pour le Web Sémantique**

Le standard C2PA (Coalition for Content Provenance and Authenticity), en cours de normalisation sous ISO/DIS 22144, utilise des structures JUMBF (JPEG Universal Metadata Box Format) pour stocker des assertions. La norme ISO/IEC 22145 étend ce modèle pour le rendre "Universel", c'est-à-dire applicable non seulement aux fichiers binaires, mais aussi au flux textuel du web et aux données sémantiques.3

#### **2.1.1 Le Manifeste Universel (Universal Manifest)**

Contrairement aux manifestes C2PA classiques qui se concentrent sur les actions d'édition (recadrage, filtre), le Manifeste Universel DPCP (U-Manifest) inclut obligatoirement des **Assertions Sémantiques**.

**Tableau 1 : Comparaison des Assertions C2PA Standards et des Extensions DPCP**

| Type d'Assertion | Standard C2PA (ISO 22144\) | Extension ISO 22145 (DPCP) | Fonctionnalité Ajoutée |
| :---- | :---- | :---- | :---- |
| **Identité** | Certificats X.509 (PKI classique) | iso.dpcp.did\_identity | Utilisation de DIDs (W3C) pour une identité persistante et décentralisée, indépendante des autorités de certification (CA).12 |
| **Action** | c2pa.actions (ex: "edited") | iso.dpcp.semantic\_intent | Déclare l'intention de l'auteur : "Information Factuelle", "Opinion", "Satire", "Donnée Capteur".13 |
| **Contenu** | Hachage du flux de pixels (Binding) | iso.dpcp.semantic\_hash | Hachage vectoriel du texte (LSH) permettant de lier le *sens* du texte et non juste la chaîne de caractères exacte.2 |
| **Référence** | c2pa.ingredient | iso.dpcp.consensus\_ref | Lien vers les manifestes d'autres sources corroborantes (essentiel pour la Phase 2). |

#### **2.1.2 Le Problème du Texte : Hachage Granulaire et Sémantique**

Lier cryptographiquement un texte est plus complexe qu'une image, car le formatage (HTML, Markdown) change souvent lors de la publication.

* **Arbres de Merkle pour le Texte :** Le protocole DPCP exige que le texte soit découpé en paragraphes canoniques. Chaque paragraphe est haché individuellement ($H\_1, H\_2,... H\_n$). Ces hachages forment les feuilles d'un Arbre de Merkle. La racine de l'arbre (Merkle Root) est signée dans le manifeste. Cela permet de vérifier l'intégrité d'une citation partielle (une phrase extraite d'un article) en fournissant la preuve de Merkle correspondante.2  
* **Hachage Sémantique (Vector Hash) :** En plus du hachage cryptographique strict (SHA-256), le manifeste inclut un "Hash Sémantique" généré par un petit modèle de langage standardisé (ex: BERT-Tiny). Ce hash permet de détecter si deux textes disent *fondamentalement la même chose* même si quelques mots diffèrent, facilitant la détection de plagiats ou de reprises légitimes.2

### **2.2 Identité et Gestion des Clés : DIDs et VCs**

L'un des freins majeurs de C2PA est sa dépendance aux PKI (Public Key Infrastructure) coûteuses. ISO 22145 remplace cette exigence par les standards du W3C.

* **Decentralized Identifiers (DIDs) :** Chaque acteur (journaliste, capteur IoT, citoyen) génère sa propre paire de clés cryptographiques. Son identité publique est son DID (ex: did:key:z6Mkq...).  
* **Verifiable Credentials (VCs) :** Pour établir la confiance, l'acteur attache des VCs à son manifeste.  
  * *Exemple :* Un journaliste signe un article avec son DID. Le manifeste contient un VC "Carte de Presse" émis par le DID de "Reporters Sans Frontières". Le vérificateur (navigateur) valide cryptographiquement que le journaliste possède bien cette accréditation, sans avoir besoin de consulter une base de données centrale.5

### **2.3 Provenance Matérielle (IoT et la "Source Zéro")**

Pour combattre les "Deepfakes" de la réalité (ex: fausses données climatiques), la norme définit la **Provenance Matérielle**.

* **Attestation de Capteur :** Les dispositifs IoT conformes utilisent des enclaves sécurisées (TPM/TEE) pour signer les données à la milliseconde de leur capture. Le manifeste inclut une assertion hardware\_attestation prouvant que la donnée n'a pas été injectée par logiciel.16  
* **Identifiants DID pour Objets (DID:IoT) :** Chaque capteur possède un DID unique. La norme intègre les protocoles d'authentification légère pour les appareils à ressources contraintes (LoRaWAN, NB-IoT) afin d'assurer que la signature ne draine pas la batterie.17

## ---

**3\. Phase 2 : La Triangulation des Sources (Le Consensus Géométrique)**

La signature prouve l'origine, mais pas la véracité. Une entité malveillante peut parfaitement signer un mensonge. La Phase 2 introduit le concept de **Consensus Géométrique** : la validation d'un fait par la convergence d'observations indépendantes.

### **3.1 Le Concept de Géométrie Sémantique**

Pour qu'un algorithme valide un fait, il doit pouvoir le "comprendre" mathématiquement.

* **Vectorisation des Assertions :** Chaque assertion factuelle (ex: "Incendie à Notre-Dame") est convertie en un vecteur multidimensionnel ($V$) dans un espace sémantique latent. La norme ISO/IEC 22145 spécifie le modèle d'embedding de référence (ou une famille de modèles compatibles) pour assurer l'interopérabilité.14  
* **Le Centroïde de Consensus :** Imaginons trois sources A, B et C rapportant un événement. Leurs vecteurs respectifs $V\_A, V\_B, V\_C$ sont projetés dans l'espace. Si les vecteurs pointent vers la même région (haute similarité cosinus), ils forment un cluster. Le **Centroïde** de ce cluster représente le "Fait Consensuel".

### **3.2 Algorithme de Triangulation et Fusion de Données**

Le protocole utilise des algorithmes de "Truth Discovery" (Découverte de la Vérité) pour automatiser cette validation.

#### **3.2.1 Modèle de Fusion Bayésienne**

L'algorithme ne compte pas simplement le nombre de sources (ce qui serait vulnérable aux bots), mais pondère chaque source par sa fiabilité estimée.  
Soit $T(f)$ la probabilité qu'un fait $f$ soit vrai. Le protocole met à jour cette probabilité itérativement :

$$P(T(f) | Observations) \\propto P(T(f)) \\times \\prod\_{s \\in Sources} P(Observation\_s | T(f), Fiabilité\_s)$$  
Où $Fiabilité\_s$ est dérivée du score de réputation (Phase 3\) et de la distance géométrique passée de la source par rapport aux consensus précédents.9

#### **3.2.2 Validation Spatio-Temporelle**

Pour les événements physiques, la triangulation sémantique est couplée à une triangulation spatiale.

* **Contraintes Spatiales :** Une assertion iso.dpcp.location signée par un capteur IoT ou une caméra C2PA doit inclure les coordonnées GPS et le rayon de validité.  
* **Algorithme de Cohérence :** Si Source A prétend "Il pleut à Paris" (donnée météo) et Source B (caméra de sécurité authentifiée à Paris) montre une image ensoleillée (vecteur visuel "soleil"), les vecteurs sémantiques et visuels sont en **Dissonance Géométrique**. Le système détecte l'anomalie par la divergence des vecteurs multimodaux.20

### **3.3 Vérification de l'Indépendance (Anti-Echo Chamber)**

La triangulation est faussée si les sources ne sont pas indépendantes (ex: 100 bots retweetant le même message).

* **Analyse du Graphe de Provenance :** Le protocole analyse les ingrédients des manifestes C2PA. Si le Manifeste de la Source B cite le Manifeste de la Source A comme "Ingrédient Original", B n'est pas une source indépendante, mais un relais.  
* **Réduction de Cluster :** L'algorithme réduit tous les nœuds dépendants à un seul "Super-Nœud" dans le calcul du consensus. Ainsi, un mensonge répété 1000 fois n'a mathématiquement que le poids de sa source originale.8

### **3.4 Le Rôle des Oracles Décentralisés**

Pour les données hors chaîne (prix des actifs, résultats sportifs), le protocole s'appuie sur des réseaux d'oracles (type Chainlink, mais standardisé).

* **Agrégation Sécurisée :** Un réseau d'oracles interroge N sources de données API. Ils utilisent un algorithme de consensus interne (ex: médiane pondérée) pour générer un manifeste unique signé par le réseau. Ce manifeste agrégé agit comme une "Source à Haute Confiance" dans la triangulation DPCP.22

## ---

**4\. Phase 3 : Le Web de Confiance (Reputation Stake)**

La Phase 3 répond à la question : "Quel poids donner à chaque vecteur?" Elle introduit un modèle économique de la vérité, inspiré de la "Preuve d'Enjeu" (Proof of Stake), mais où la monnaie est la Réputation.

### **4.1 Le Jeton de Réputation (Reputation Stake Token \- RST)**

Le standard définit un actif numérique non transférable (Soulbound Token), le **RST**.

* **Acquisition :** Le RST ne peut pas être acheté. Il est "miné" (gagné) uniquement lorsque les assertions d'une entité sont corroborées par le consensus géométrique futur. Si vous rapportez un fait 10 minutes avant tout le monde, et que ce fait est ensuite validé par 50 sources indépendantes, votre gain en RST est maximal (Prime de Découverte).  
* **Slashing (Pénalité) :** Si une entité signe une assertion qui s'avère être en dissonance totale avec le consensus final (ex: un deepfake avéré), une partie de son RST est "brûlée". Cela impose un coût prohibitif à la création de fausses nouvelles.25

### **4.2 Algorithme EigenTrust et Résistance Sybil**

Pour calculer le score global de confiance d'un nœud, le protocole utilise une variante de l'algorithme **EigenTrust**.27

* **Confiance Locale ($c\_{ij}$) :** La mesure de combien le nœud $i$ fait confiance au nœud $j$, basée sur l'historique de leurs interactions (corroborations passées).  
* **Confiance Globale ($t\_i$) :** Le vecteur propre gauche principal de la matrice de confiance locale. Cela permet de calculer la réputation d'un nœud en agrégeant la "confiance de ceux qui sont de confiance".  
* **Ancres de Confiance (Trust Anchors) :** Pour initialiser le système et éviter les attaques Sybil (création de faux réseaux de confiance), le calcul est pondéré par la distance graphologique par rapport à des "Ancres" pré-identifiées (Universités, Institutions Scientifiques, Archives Nationales). Cependant, contrairement à un système centralisé, la liste des ancres peut être configurée par l'utilisateur final ou son fournisseur de "Reality Overlay".29

### **4.3 Score de Cohérence Contextuelle**

La réputation n'est pas universelle. Un expert en virologie n'est pas nécessairement fiable en géopolitique.

* **Vecteurs de Réputation Sectoriels :** Le RST est multidimensionnel. Un DID possède un score pour chaque catégorie du schéma Schema.org (ex: RST:MedicalStudy, RST:SportsEvent, RST:PoliticalClaim).  
* **Pondération Dynamique :** Lors de la triangulation d'une assertion médicale, l'algorithme applique le poids RST:MedicalStudy des sources. Cela permet d'exclure le bruit des "influenceurs" généralistes sur des sujets techniques pointus.8

## ---

**5\. Phase 4 : L'Interface Utilisateur (Le "Reality Overlay")**

Toute cette complexité cryptographique et algorithmique doit être rendue invisible et intuitive pour l'utilisateur final. C'est le rôle du **Reality Overlay** (Calque de Réalité).

### **5.1 Standardisation Visuelle (Le Protocole Tricolore)**

La norme ISO 22145 définit strictement les conditions d'affichage des indicateurs de confiance dans les navigateurs et les lunettes de réalité augmentée.

**Tableau 2 : Matrice de Décision du Reality Overlay**

| Indicateur | État | Conditions Techniques Requises | Signification pour l'Utilisateur |
| :---- | :---- | :---- | :---- |
| **VERT** 🟢 | **VÉRIFIÉ** | 1\. Signature C2PA valide (Provenance OK) 2\. Consensus Géométrique \> Seuil $\\tau$ (ex: 0.9) 3\. Sources indépendantes \> 3 4\. Score RST moyen élevé | "Ce contenu est authentique et corroboré par plusieurs sources fiables indépendantes." |
| **ORANGE** 🟠 | **NON CORROBORÉ** | 1\. Signature C2PA valide 2\. Consensus insuffisant (manque de sources ou vecteurs dispersés) | "Nous savons qui a publié cela, mais c'est une information en développement ou non confirmée." (État par défaut des "Breaking News"). |
| **ROUGE** 🔴 | **DISSONANT** | 1\. Signature C2PA valide 2\. Consensus Géométrique en opposition forte (Distance Cosinus \> Seuil de rejet) 3\. Ou Signature Invalide/Révoquée | "Attention : Ce contenu contredit le consensus actuel de sources fiables ou a été altéré." |
| **GRIS** ⚪ | **NON SIGNÉ** | Pas de manifeste DPCP/C2PA | "Contenu hors système (Legacy Web)." |

### **5.2 Intégration Navigateur via W3C Digital Credentials**

L'implémentation technique ne repose pas sur une extension tierce (plugin), mais sur l'API native **W3C Digital Credentials**.31

* Le navigateur agit comme "Vérificateur".  
* Lors du chargement d'une page, le navigateur détecte les balises \<script type="application/dpcp+ld+json"\>.  
* Il exécute une vérification locale (Signature) et interroge un "Nœud Léger" du réseau DPCP pour obtenir le statut de consensus (Phase 2/3).  
* L'indicateur (Vert/Orange/Rouge) s'affiche dans la barre d'adresse (Chrome/Omnibox), garantissant que le site web ne peut pas falsifier son propre statut de vérité via CSS.5

### **5.3 UX Détail : La "Carte Nutritionnelle" de l'Information**

Au survol de l'indicateur, une carte contextuelle (basée sur les recommandations UX de C2PA mais enrichie) s'affiche :

1. **Chaîne de Provenance :** "Créé par Caméra Sony A7 \-\> Edité par Adobe Photoshop (Recadrage) \-\> Publié par Le Monde."  
2. **Graphe de Triangulation :** Une visualisation simplifiée montrant le fait central connecté à ses sources corroborantes (liens verts).  
3. **Score de l'Émetteur :** "Ce diffuseur est dans le top 1% de fiabilité sur les sujets 'Climat'."

### **5.4 Accessibilité**

La norme impose des balises ARIA spécifiques pour que les lecteurs d'écran annoncent le statut de vérité ("Alerte : Contenu Dissonant détecté") avant de lire le contenu, protégeant ainsi les utilisateurs malvoyants de la désinformation.32

## ---

**6\. Architecture Technique et Sécurité**

### **6.1 Structure de Données (JSON-LD Schema)**

Le cœur du protocole est le schéma JSON-LD qui encapsule toutes les phases. Il étend schema.org/ClaimReview.33

JSON

{  
  "@context": \["https://www.w3.org/ns/did/v1", "https://iso.org/22145/v1"\],  
  "id": "did:dpcp:UUID-DE-L-ASSERTION",  
  "type": "TruthAssertion",  
  "provenance": {  
    "signer": "did:web:lemonde.fr",  
    "signature\_c2pa": "Base64String...",  
    "hardware\_proof": "TPM\_Attestation\_String"  
  },  
  "semantic\_payload": {  
    "text\_content": "La température à Paris est de 20°C.",  
    "vector\_embedding": "\[0.023, \-0.114,...\]",   
    "topic": "Weather/City",  
    "lsh\_hash": "a1b2c3d4..."  
  },  
  "triangulation\_data": {  
    "linked\_manifests": \["did:dpcp:source\_meteo\_france", "did:dpcp:sensor\_iot\_77"\],  
    "consensus\_status": "pending\_validation"  
  }  
}

Ce format permet l'interopérabilité totale entre les systèmes d'information, les moteurs de recherche et les agents IA.

### **6.2 Sécurité et Résistance aux Attaques**

* **Attaques Sybil :** La combinaison de l'EigenTrust (réputation transitive) et de la vérification des VCs (ex: exiger un VC "Entité Légale" pour avoir un poids \> 0\) rend la création de fermes de bots inefficace. Le coût pour "construire" une réputation suffisante pour influencer le consensus est économiquement dissuasif par rapport au gain d'une campagne de désinformation.29  
* **Modèles d'IA Empoisonnés (Poisoning) :** Si le modèle de vectorisation est biaisé, le consensus l'est aussi. La norme impose l'utilisation de modèles d'embedding "Open Weights" hachés et audités. Le protocole supporte le "Multi-Model Consensus" : si le modèle A et le modèle B donnent des vecteurs divergents pour le même texte, une alerte d'ambiguïté est levée.35

## ---

**7\. Conclusion et Perspectives**

La norme ISO/IEC 22145 et le protocole DPCP ne prétendent pas définir une "Vérité Absolue", concept philosophique hors de portée de la technologie. Ils définissent une **Vérité Consensuelle Vérifiable**. En liant cryptographiquement la provenance (Phase 1), en automatisant la corroboration par la géométrie vectorielle (Phase 2), en incitant économiquement à l'honnêteté (Phase 3\) et en rendant le résultat visible (Phase 4), ce système crée un système immunitaire pour le Web.

L'adoption de ce standard permettra de passer d'un Web de l'Information, vulnérable et bruyant, à un **Web de la Connaissance**, résilient et digne de confiance. C'est l'étape nécessaire pour que nos sociétés numériques survivent à l'ère de l'intelligence artificielle générative.

---

*Fin du rapport conceptuel.*

#### **Sources des citations**

1. Content Credentials: Strengthening Multimedia Integrity in the Generative AI Era \- DoD, consulté le janvier 8, 2026, [https://media.defense.gov/2025/Jan/29/2003634788/-1/-1/0/CSI-CONTENT-CREDENTIALS.PDF](https://media.defense.gov/2025/Jan/29/2003634788/-1/-1/0/CSI-CONTENT-CREDENTIALS.PDF)  
2. Cryptographic Signature of LLM-Generated Texts: State, Prospects, and Limitations of the C2PA Standard \- Bernard GRENAT, consulté le janvier 8, 2026, [https://bernard-grenat.medium.com/cryptographic-signature-of-llm-generated-texts-state-prospects-and-limitations-of-the-c2pa-45bdf56a82db](https://bernard-grenat.medium.com/cryptographic-signature-of-llm-generated-texts-state-prospects-and-limitations-of-the-c2pa-45bdf56a82db)  
3. C2PA Specifications, consulté le janvier 8, 2026, [https://spec.c2pa.org/specifications/specifications/2.2/index.html](https://spec.c2pa.org/specifications/specifications/2.2/index.html)  
4. ISO/DIS 22144, Authenticity of Information \- Content Credentials, consulté le janvier 8, 2026, [https://www.asist.org/2025/03/19/iso-22144-authenticity-information-standards/](https://www.asist.org/2025/03/19/iso-22144-authenticity-information-standards/)  
5. Digital Identities: Getting to Know the Verifiable Digital Credential Ecosystem | NIST, consulté le janvier 8, 2026, [https://www.nist.gov/blogs/cybersecurity-insights/digital-identities-getting-know-verifiable-digital-credential-0](https://www.nist.gov/blogs/cybersecurity-insights/digital-identities-getting-know-verifiable-digital-credential-0)  
6. Verifiable credentials \- Wikipedia, consulté le janvier 8, 2026, [https://en.wikipedia.org/wiki/Verifiable\_credentials](https://en.wikipedia.org/wiki/Verifiable_credentials)  
7. Decentralized Identifiers (DIDs) v1.0 \- W3C, consulté le janvier 8, 2026, [https://www.w3.org/TR/did-1.0/](https://www.w3.org/TR/did-1.0/)  
8. A Survey on Truth Discovery: Concepts, Methods, Applications, and Opportunities, consulté le janvier 8, 2026, [https://www.computer.org/csdl/journal/bd/2025/02/10587116/1YkwRXXfMli](https://www.computer.org/csdl/journal/bd/2025/02/10587116/1YkwRXXfMli)  
9. \[PDF\] Truth Discovery Algorithms: An Experimental Evaluation | Semantic Scholar, consulté le janvier 8, 2026, [https://www.semanticscholar.org/paper/Truth-Discovery-Algorithms%3A-An-Experimental-QCRI-Waguih-Berti/701239a3f657dd50ba4d125803e05424c48e0f92](https://www.semanticscholar.org/paper/Truth-Discovery-Algorithms%3A-An-Experimental-QCRI-Waguih-Berti/701239a3f657dd50ba4d125803e05424c48e0f92)  
10. A Survey on Truth Discovery: Concepts, Methods, Applications, and Opportunities, consulté le janvier 8, 2026, [https://research.usq.edu.au/download/0139ae81792a5393de4828ffbb80aa8d97319c6b921e9f06249b3004f9fcd000/2291991/A\_Survey\_on\_Truth\_Discovery\_Concepts\_Methods\_Applications\_and\_Opportunities.pdf](https://research.usq.edu.au/download/0139ae81792a5393de4828ffbb80aa8d97319c6b921e9f06249b3004f9fcd000/2291991/A_Survey_on_Truth_Discovery_Concepts_Methods_Applications_and_Opportunities.pdf)  
11. 1\. Introduction \- C2PA, consulté le janvier 8, 2026, [https://c2pa.org/wp-content/uploads/sites/33/2025/10/content\_credentials\_wp\_0925.pdf](https://c2pa.org/wp-content/uploads/sites/33/2025/10/content_credentials_wp_0925.pdf)  
12. Decentralized Identifiers (DIDs) v1.1 \- W3C, consulté le janvier 8, 2026, [https://www.w3.org/TR/did-1.1/](https://www.w3.org/TR/did-1.1/)  
13. C2PA Implementation Guidance :: C2PA Specifications, consulté le janvier 8, 2026, [https://spec.c2pa.org/specifications/specifications/2.2/guidance/Guidance.html](https://spec.c2pa.org/specifications/specifications/2.2/guidance/Guidance.html)  
14. A Survey on Truth Discovery \- SIGKDD, consulté le janvier 8, 2026, [https://www.kdd.org/exploration\_files/Article1\_17\_2.pdf](https://www.kdd.org/exploration_files/Article1_17_2.pdf)  
15. How C2PA Enhances Digital Provenance \- Identity.com, consulté le janvier 8, 2026, [https://www.identity.com/how-c2pa-enhances-digital-provenance/](https://www.identity.com/how-c2pa-enhances-digital-provenance/)  
16. Data Provenance for IoT with Light Weight Authentication and Privacy Preservation \- Electrical and Computer Engineering, consulté le janvier 8, 2026, [https://www.ece.nus.edu.sg/stfpage/bsikdar/papers/iotj\_19b.pdf](https://www.ece.nus.edu.sg/stfpage/bsikdar/papers/iotj_19b.pdf)  
17. IoT Device Authentication: Why It Matters and How to Implement It \- Somco Software, consulté le janvier 8, 2026, [https://somcosoftware.com/en/blog/iot-device-authentication-why-it-matters-and-how-to-implement-it](https://somcosoftware.com/en/blog/iot-device-authentication-why-it-matters-and-how-to-implement-it)  
18. Open W3C standard for IoT: Web of Things 1.1 specifications published | cloud-infrastructure, consulté le janvier 8, 2026, [https://blogs.oracle.com/cloud-infrastructure/open-w3c-standard-for-iot-web-of-things](https://blogs.oracle.com/cloud-infrastructure/open-w3c-standard-for-iot-web-of-things)  
19. A Multi-truth Discovery Algorithm based on Statement Value Grouping and Data Source Information Richness | Frontiers in Science and Engineering, consulté le janvier 8, 2026, [https://bcpublication.org/index.php/FSE/article/view/6226](https://bcpublication.org/index.php/FSE/article/view/6226)  
20. Application of spatio-temporal data-driven and machine learning algorithms for security assessment \- Welcome to DTU Research Database, consulté le janvier 8, 2026, [https://orbit.dtu.dk/en/publications/application-of-spatio-temporal-data-driven-and-machine-learning-a/](https://orbit.dtu.dk/en/publications/application-of-spatio-temporal-data-driven-and-machine-learning-a/)  
21. IoT Data Validation Using Spatial and Temporal Correlations | Request PDF \- ResearchGate, consulté le janvier 8, 2026, [https://www.researchgate.net/publication/337722208\_IoT\_Data\_Validation\_Using\_Spatial\_and\_Temporal\_Correlations](https://www.researchgate.net/publication/337722208_IoT_Data_Validation_Using_Spatial_and_Temporal_Correlations)  
22. 2EZBFT for Decentralized Oracle Consensus with Distant Smart Terminals \- PMC, consulté le janvier 8, 2026, [https://pmc.ncbi.nlm.nih.gov/articles/PMC12567151/](https://pmc.ncbi.nlm.nih.gov/articles/PMC12567151/)  
23. Decentralized Oracles vs. Centralized Oracles: A Deep Dive into Trust Models, consulté le janvier 8, 2026, [https://dev.to/bandojay/decentralized-oracles-vs-centralized-oracles-a-deep-dive-into-trust-models-bb2](https://dev.to/bandojay/decentralized-oracles-vs-centralized-oracles-a-deep-dive-into-trust-models-bb2)  
24. (PDF) Decentralized Oracle Networks and Data Integrity in DeFi \- ResearchGate, consulté le janvier 8, 2026, [https://www.researchgate.net/publication/392557172\_Decentralized\_Oracle\_Networks\_and\_Data\_Integrity\_in\_DeFi](https://www.researchgate.net/publication/392557172_Decentralized_Oracle_Networks_and_Data_Integrity_in_DeFi)  
25. Research on Oracle Technology Based on Multi-Threshold Aggregate Signature Algorithm and Enhanced Trustworthy Oracle Reputation Mechanism \- MDPI, consulté le janvier 8, 2026, [https://www.mdpi.com/1424-8220/24/2/502](https://www.mdpi.com/1424-8220/24/2/502)  
26. Blockchain Oracle Network with Reputation-Based Data Quality Assurance \- IJFMR, consulté le janvier 8, 2026, [https://www.ijfmr.com/papers/2025/5/56302.pdf](https://www.ijfmr.com/papers/2025/5/56302.pdf)  
27. The EigenTrust Algorithm for Reputation Management in P2P Networks \- ResearchGate, consulté le janvier 8, 2026, [https://www.researchgate.net/publication/2904367\_The\_EigenTrust\_Algorithm\_for\_Reputation\_Management\_in\_P2P\_Networks](https://www.researchgate.net/publication/2904367_The_EigenTrust_Algorithm_for_Reputation_Management_in_P2P_Networks)  
28. The EigenTrust Algorithm for Reputation Management in P2P Networks \- Stanford NLP Group, consulté le janvier 8, 2026, [https://nlp.stanford.edu/pubs/eigentrust.pdf](https://nlp.stanford.edu/pubs/eigentrust.pdf)  
29. Sybil attack \- Wikipedia, consulté le janvier 8, 2026, [https://en.wikipedia.org/wiki/Sybil\_attack](https://en.wikipedia.org/wiki/Sybil_attack)  
30. Sybilproof reputation mechanisms \- ResearchGate, consulté le janvier 8, 2026, [https://www.researchgate.net/publication/228367243\_Sybilproof\_reputation\_mechanisms](https://www.researchgate.net/publication/228367243_Sybilproof_reputation_mechanisms)  
31. Digital Credentials \- W3C, consulté le janvier 8, 2026, [https://www.w3.org/TR/digital-credentials/](https://www.w3.org/TR/digital-credentials/)  
32. ClaimReview \- Schema.org Type, consulté le janvier 8, 2026, [https://schema.org/ClaimReview](https://schema.org/ClaimReview)  
33. Fact Check (ClaimReview) Markup for Search \- Google for Developers, consulté le janvier 8, 2026, [https://developers.google.com/search/docs/appearance/structured-data/factcheck](https://developers.google.com/search/docs/appearance/structured-data/factcheck)  
34. Conflicting Schema.org labels · Issue \#43 · c2pa-org/specifications \- GitHub, consulté le janvier 8, 2026, [https://github.com/c2pa-org/specifications/issues/43](https://github.com/c2pa-org/specifications/issues/43)  
35. Guidance for Artificial Intelligence and Machine Learning :: C2PA Specifications, consulté le janvier 8, 2026, [https://spec.c2pa.org/specifications/specifications/2.2/ai-ml/ai\_ml.html](https://spec.c2pa.org/specifications/specifications/2.2/ai-ml/ai_ml.html)
