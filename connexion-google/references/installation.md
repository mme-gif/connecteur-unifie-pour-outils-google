# Mise en place des connexions de l'IA

À faire une seule fois. Avance d'une étape par message et attends la réponse avant la suivante. Passe celles qui sont déjà faites. Les étapes 3 et 4 demandent un ordinateur, ou à défaut le navigateur cloud ; les autres se font aussi depuis un téléphone.

## 1. Créer le compte Google de l'IA

L'utilisateur le crée lui-même sur https://accounts.google.com/signup, car tu n'as pas le droit de créer un compte. Conseille-lui :

- un nom clair, par exemple « Assistant de » suivi de son prénom, pour que ses contacts sachent à qui ils ont affaire ;
- un mot de passe qui ne sert nulle part ailleurs ;
- son propre téléphone et sa propre adresse en récupération, pour garder la main sur le compte ;
- la validation en deux étapes, sur son téléphone.

Demande-lui l'adresse créée, jamais le mot de passe.

## 2. Créer le carnet

Fais-le tout de suite, pour que la suite puisse reprendre dans une autre conversation. Avec l'accord de l'utilisateur :

1. Crée dans Google Drive un dossier nommé « Connexions IA » (`create_file`, `contentMimeType` à `application/vnd.google-apps.folder`).
2. Ajoute les fiches `Compte IA = …` et `Compte perso = …`, avec les adresses complètes. Demande la seconde à l'utilisateur au lieu de la deviner.
3. Demande quelles applis peuvent utiliser son compte perso et crée une fiche pour chacune, par exemple `canva.com | perso | Google`. Toutes les autres passeront par le compte IA.

Le format des fiches est décrit dans la section 5 de `SKILL.md`.

## 3. Connecter ce compte au navigateur de l'IA

Dans l'appli Claude sur l'ordinateur, ouvre `https://accounts.google.com/` dans le navigateur intégré et laisse l'utilisateur se connecter, dans le formulaire sécurisé ou directement dans la page. La session reste ouverte pour les fois suivantes, tant que les données de navigation ne sont pas effacées.

Si Google répond « Ce navigateur ou cette application ne sont peut-être pas sécurisés », ne contourne pas ce contrôle. Deux solutions sont prévues :

1. **Importer la session.** L'utilisateur se connecte au compte IA dans un navigateur habituel. Dans le panneau du navigateur intégré, il ouvre le menu **⋮**, choisit **Import cookies** (importer les cookies) et ne garde que Google. L'import marche depuis Chrome, Edge, Brave, Chromium ou Firefox sur macOS et Linux, et depuis Firefox seulement sur Windows.
2. **Un profil Chrome réservé à l'IA.** L'utilisateur ajoute un profil dans Chrome, y connecte le compte IA et y installe l'extension Claude in Chrome. Ce profil remplace alors le navigateur intégré. Vérifie à chaque connexion que tu agis dans le bon profil.

**Sans ordinateur**, il reste le navigateur cloud, une bêta ouverte peu à peu aux offres Pro, Max et Ultra. La connexion y dure le temps de la conversation, sauf si l'utilisateur enregistre l'identifiant quand Claude le propose.

## 4. Recevoir les mails de l'IA dans la boîte de l'utilisateur

Ce transfert te permet de trouver les codes depuis n'importe quel appareil. L'utilisateur voit aussi tout ce que reçoit le compte IA.

Dans le Gmail du compte IA, sur ordinateur, l'utilisateur :

1. ouvre ⚙, **Voir tous les paramètres**, puis **Transfert et POP/IMAP** ;
2. choisit **Ajouter une adresse de transfert** et saisit sa propre adresse Gmail ;
3. confirme avec le message que Google envoie à cette adresse ;
4. revient sur la page, choisit **Transférer une copie des messages reçus à…**, puis enregistre en bas de page.

Le connecteur Gmail doit être branché sur la boîte de l'utilisateur : https://claude.ai/customize/connectors. Pour vérifier, propose d'envoyer un message d'essai au compte IA, puis cherche `to:adresse-du-compte-IA newer_than:1d`.

## 5. Préparer le compte perso (facultatif)

Pour les applis où tu agis avec le compte de l'utilisateur, il installe l'extension Claude in Chrome dans son Chrome habituel : https://support.claude.com/en/articles/12012173. Il y est déjà connecté à ses applis, il n'y a rien d'autre à faire.

## 6. Essayer

Propose une première appli simple, sans données sensibles. Suis la section 3 de `SKILL.md` : l'utilisateur fait l'inscription, tu reprends la main. Ferme ensuite l'onglet, rouvre l'appli et vérifie que tu es toujours connecté.
