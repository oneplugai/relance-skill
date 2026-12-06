# Relance : le skill Claude qui sait qui vous devez relancer

**Vous envoyez un devis… et le client ne répond jamais. La relance passe à la trappe. L'argent dort.**

Ce skill gratuit pour Claude relit vos mails envoyés et vous sort, en une seule demande :

- 💤 **L'argent qui dort** : le total de vos factures impayées et de vos devis sans réponse, en euros.
- 🔁 **Qui relancer, dans l'ordre** : chaque conversation a un score d'urgence (montant, jours d'attente, échéance).
- ✍️ **Le brouillon de relance déjà écrit**, dans la bonne conversation, au bon ton : rappel léger à J+3, relance directe à J+7, dernier message à J+14. Pour les factures : rappel, 1re relance, 2e relance, relance ferme, selon le retard.
- 📥 **Ce que vous devez** encore : les réponses en attente et les promesses oubliées (« je vous envoie des créneaux »…).
- 📅 **Et chaque lundi à 8 h, tout seul**, si vous le souhaitez.

**Il n'envoie jamais rien.** Vous relisez, vous cliquez sur « Envoyer ». Il ne supprime rien, ne déplace rien.

---

## Ce qu'il vous faut

- **Claude** (application Claude ou Claude Code).
- **Votre boîte mail connectée à Claude** : connecteur Gmail (ou Outlook) dans l'application Claude, ou un serveur MCP mail dans Claude Code.
- Pour la relance automatique du lundi : un **abonnement Claude payant** (les tâches planifiées n'existent pas en version gratuite).

## L'installer

### Le plus simple : demandez à Claude

Collez ce lien dans Claude Code et écrivez : « Installe ce skill pour moi »
```
https://github.com/oneplugai/relance-skill
```

### Claude Code, en plugin

Dans votre terminal :
```bash
claude plugin marketplace add oneplugai/relance-skill
claude plugin install relance@oneplugai
```
Puis ouvrez une nouvelle session Claude Code.

### Claude Code, à la main

```bash
git clone https://github.com/oneplugai/relance-skill
mkdir -p ~/.claude/skills && cp -r relance-skill/skills/relance ~/.claude/skills/
```

### Application Claude (web ou bureau)

1. Téléchargez le skill en .zip : [oneplugai.com/guides/relance-skill.zip](https://oneplugai.com/guides/relance-skill.zip)
2. Dans Claude : **Paramètres → Capacités → Skills**, ajoutez le .zip.

## L'utiliser

Écrivez simplement :
```
Qui je dois relancer ?
```
ou
```
/relance sur mes mails envoyés des 30 derniers jours
```

À la fin, il vous propose de le faire tout seul **chaque lundi à 8 h**. Vous répondez oui, c'est réglé.

## À quoi ressemble le rapport (exemple, données inventées)

> **💤 4 750 € qui dorment** : 2 factures (3 200 €), 1 devis (1 550 €)
>
> | Score | Qui | Objet | Type | Montant | Attente | Niveau |
> |---|---|---|---|---|---|---|
> | 95 | Studio Lumen | Facture F-2026-031 | facture | 2 000 € | 12 j, échue | 1re relance |
> | 80 | Agence Nova | Devis site vitrine | devis | 1 550 € | 8 j | J+7 |
> | 70 | Boulangerie Marc | Facture F-2026-028 | facture | 1 200 € | 5 j | rappel courtois |
> | 40 | Clara (podcast) | Proposition de collaboration | partenariat | non indiqué | 4 j | J+3 |
>
> **📥 Réponse que vous devez** : Julie (comptable) attend votre relevé d'octobre depuis jeudi.
>
> ✍️ 4 brouillons prêts dans Gmail. Rien n'a été envoyé.

## Les règles qu'il respecte

- Il ouvre **chaque conversation en entier** (la liste rapide de Gmail peut afficher « 1 message » alors qu'il y en a plusieurs).
- Une **réponse automatique** (« Merci pour votre message ») n'est pas une vraie réponse.
- **2 relances sans réponse ? Pas de troisième** : il vous propose de classer le dossier.
- Si un client écrit qu'il a payé, il ne le relance pas : il vous demande de vérifier.
- **Jamais de menace, de pénalité ni de mise en demeure** que vous n'avez pas demandées. Pour le juridique : votre expert-comptable.
- Des messages courts (3 à 5 phrases), une seule demande claire, pas de « je me permets de vous relancer ».

## ⚠️ Information Importante

- Il ne voit que ce qui est **écrit dans vos mails**. Une facture envoyée par un logiciel de facturation sans passer par votre boîte, il ne la voit pas.
- **Relisez toujours les brouillons** : Claude ne connaît pas toute l'histoire avec votre client.
- Il n'invente jamais un montant : s'il n'est pas écrit, il met « non indiqué ».

---

Par **OnePlugAI** · [oneplugai.com](https://oneplugai.com) · Le guide pas à pas : [oneplugai.com/guides/relance-skill.pdf](https://oneplugai.com/guides/relance-skill.pdf)

Licence MIT.
