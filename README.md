# GAMAX Relances

**Votre tableau de bord de relances, piloté au vocal depuis Telegram.**

Pour les agents et mandataires immobiliers qui perdent le fil de leurs relances.

1. Après une visite ou un appel, vous envoyez **un vocal ou un texte** à votre bot Telegram.
2. Claude **range tout** : la fiche contact, le besoin, le budget, l'objection et le bien visité.
3. Les **relances se planifient seules** dans un agenda semaine et mois (acheteur J+1, J+4, J+10 ; vendeur J+2, J+15, J+30), ou à la date que vous dites.
4. Chaque matin, vous recevez **le récap de vos relances** sur Telegram.
5. En un clic, Claude rédige **le SMS, l'email et les points à aborder au téléphone**, à partir de l'historique du contact.

Gratuit, sans abonnement, sans clé, et **vos données restent sur votre ordinateur**.

## Installation

Comptez 15 minutes. Il vous faut un ordinateur (Mac ou Windows), un compte Claude et Telegram sur votre téléphone. Aucune autre inscription, aucune clé.

### 1. Installer l'app de bureau Claude

Si ce n'est pas déjà fait, téléchargez-la sur **claude.ai/download**, installez-la et connectez-vous.

### 2. Télécharger le fichier de l'app

En haut de cette page, cliquez sur le bouton vert **Code**, puis sur **Download ZIP**. Ouvrez le fichier téléchargé (double-clic) : vous obtenez un dossier qui contient **gamax.ai-relance.html**.

### 3. Créer votre app dans Claude

1. Dans l'app de bureau Claude, ouvrez une nouvelle conversation.
2. Glissez-y le fichier **gamax.ai-relance.html**.
3. Copiez-collez ce message et envoyez-le :

```
Publie ce fichier tel quel comme artifact, sans le modifier, et déclare les capacités desktop, sample et dictation.
```

4. Quand la page s'affiche, cliquez sur **Installer comme application** (le bouton dans la page, ou « Install as app » dans le menu de l'artifact).
5. Ouvrez l'app, cliquez sur **Autoriser** et acceptez. Les contacts sont enregistrés dans un dossier **GamaxRelances** de votre ordinateur.

> L'app doit être publiée depuis **votre** compte Claude. Une copie publiée par quelqu'un d'autre ne peut pas enregistrer de fichiers sur votre ordinateur ni parler à Telegram.

### 4. Créer votre bot Telegram

1. Dans Telegram, cherchez **@BotFather** (avec le badge bleu officiel).
2. Envoyez `/newbot`.
3. Donnez un nom, par exemple « Mes relances ».
4. Donnez un identifiant qui finit par `bot`, par exemple `relances_julie_bot`.
5. BotFather vous envoie un code du type `123456789:AAH...`. Copiez-le.
6. Dans l'app, onglet **Réglages**, étape 1 : collez le code puis **Enregistrer et tester**.

### 5. Relier votre téléphone

Dans Telegram, ouvrez votre nouveau bot et envoyez `/start`. L'app doit être ouverte. Le bot répond « Bot relié ».

### 6. Activer Claude

Onglet **Réglages**, étape 3 : cliquez sur **Activer Claude** et acceptez. C'est votre compte Claude qui range les notes et rédige les messages.

### 7. Dicter depuis l'app

Dans la barre « Notez une visite ou un appel », cliquez sur le **micro**, parlez, puis cliquez sur **OK** : Claude analyse la note, met à jour le contact et les relances, et la ligne se vide. La première fois, acceptez l'accès au micro.

Dans l'app installée, le micro utilise le moteur de transcription de l'ordinateur : activez d'abord les vocaux (étape 8, Réglages, étape 4).

### 8. Parler au bot

**Le plus simple, rien à régler :** dans la conversation avec votre bot, appuyez sur le **micro de votre clavier** (pas le micro de Telegram), parlez, puis envoyez. Votre téléphone transforme votre voix en texte.

**Pour envoyer de vrais messages vocaux** (facultatif) : onglet **Réglages**, étape 4, bouton **Activer les vocaux**. L'app télécharge une seule fois son moteur de transcription (environ 250 Mo, quelques minutes). C'est gratuit, sans compte et sans clé, et vos vocaux ne quittent pas votre ordinateur.

## Utilisation

**Les règles de l'assistant, pour éviter toute erreur :**
- Il ne crée un contact **que si vous le demandez** : « nouveau client Paul Martin, … ».
- Sinon, il cherche le client dans vos contacts, même mal orthographié par la dictée. S'il hésite, il vous demande : « Est-ce bien M. Dupont ? ». Répondez par le numéro, « oui », « nouveau » ou « non ». Dans l'app, la question apparaît aussi dans **À confirmer**.
- Si la note ne contient rien d'utile, il ne touche à rien.

Après une visite ou un appel, envoyez un vocal ou un texte au bot :

> « Visite du T3 rue Gambetta avec M. Dupont, 06 12 34 56 78. Il aime la luminosité mais trouve le prix élevé, budget 250 000 maximum, il veut un extérieur. Rappelle-le jeudi. »

Le bot répond avec le contact, les relances prévues et un SMS déjà rédigé. Chaque jour, à la première ouverture de l'app après 7 h, vous recevez le récap de vos relances sur Telegram. Tapez `/jour` pour le revoir.

**Posez-lui vos questions**, sur Telegram ou dans le panneau **Agent IA** à droite de l'app (au clavier ou au micro) : « C'est quoi ma journée ? », « Et demain ? », « Ma semaine ? », « Quand dois-je rappeler M. Dupont ? ». Commandes rapides : `/jour`, `/demain`, `/semaine`.

Dans l'app, onglet **Aujourd'hui**, bouton **Rédiger les messages** : Claude propose un SMS, un email et 3 points pour l'appel, à partir de tout l'historique du contact.

## Bon à savoir

- **L'ordinateur doit être allumé avec l'app ouverte** pour que le bot réponde. Si l'app est fermée, Telegram garde vos messages environ 24 heures et l'app les traite à la réouverture.
- **Vos données restent chez vous** : contacts, notes et relances sont dans le dossier `GamaxRelances` de votre ordinateur. Les vocaux sont transcrits sur votre ordinateur, puis effacés. Seul le texte de vos notes est envoyé à Claude pour être rangé.
- **Rien n'est envoyé à vos clients sans vous** : l'app prépare les messages, c'est vous qui les envoyez.
- Le contact marqué « exemple » sert à découvrir l'app. Supprimez-le depuis l'onglet **Aujourd'hui**.

## Un problème ?

| Ce que vous voyez | Solution |
|---|---|
| « Accès à l'ordinateur refusé pour cette copie » | L'app a été publiée depuis un autre compte. Refaites l'étape 3 depuis le vôtre. |
| « Telegram refuse ce code » | Recopiez le code complet donné par BotFather, sans espace. |
| Le bot ne répond pas | Vérifiez que l'app est ouverte et que le point en bas du menu de gauche est vert. |
| « Les vocaux ne sont pas encore activés » | Utilisez le micro du clavier, ou faites l'étape 8. |
| Le bot met du temps à répondre à un vocal | Normal : la transcription se fait sur l'ordinateur. Comptez quelques secondes par minute de vocal. |
| « Claude n'est pas activé » | Refaites l'étape 6. Les notes reçues entre-temps attendent dans **Notes à traiter**. |

---

Ressource offerte par **GAMAX AI**. Pour aller plus loin (envoi automatique, agenda, publication d'annonces, tableau de bord à votre logo) : https://calendly.com/contact-gamax/la-methode-gamax-academy
