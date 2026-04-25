# ⚙️ CONFIGURATION - SDR Agent V2

## Variables d'Environnement Requises

### 📧 Configuration Email

| Variable | Description | Exemple |
|----------|-------------|---------|
| `AGENT_EMAIL` | Email de l'agent (expéditeur) | `agent@mondomaine.com` |
| `AGENT_NAME` | Nom affiché | `Jean Dupont` |
| `ADMIN_EMAIL` | Email admin pour supervision | `admin@mondomaine.com` |
| `BREVO_DOMAIN` | Domaine pour Message-ID | `mondomaine.com` |
| `BREVO_API_KEY` | Clé API Brevo | `xkeysib-xxxxx` |

### 🤖 Configuration LLM

| Variable | Description | Exemple |
|----------|-------------|---------|
| `LLM_API_URL` | URL de l'API LLM | `https://api.digitalocean.com/v1/chat/completions` |
| `LLM_API_KEY` | Clé API | `sk-xxxxx` |
| `LLM_MODEL` | Modèle à utiliser | `llama-3.1-70b-instruct` |
| `SYSTEM_PROMPT_V2` | System prompt complet | (contenu de SYSTEM_PROMPT_V2.md) |

### 📱 Configuration Slack

| Variable | Description | Exemple |
|----------|-------------|---------|
| `SLACK_WEBHOOK_URL` | Webhook pour alertes | `https://hooks.slack.com/services/xxx/yyy/zzz` |

---

## 🚀 Configuration Rapide (n8n)

### 1. Credentials Gmail

Créer un credential **Gmail OAuth2** avec:
- `gmail.readonly`
- `gmail.send`

### 2. Environment Variables

Aller dans **Settings > Environment Variables** et ajouter:

```bash
AGENT_EMAIL=agent@mondomaine.com
AGENT_NAME=Jean Dupont
ADMIN_EMAIL=admin@mondomaine.com
BREVO_DOMAIN=mondomaine.com
BREVO_API_KEY=xkeysib-votre-cle
LLM_API_URL=https://api.votre-llm.com/v1/chat/completions
LLM_API_KEY=votre-cle-api
LLM_MODEL=nom-du-modele
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/xxx
```

### 3. System Prompt

Créer une variable d'environnement `SYSTEM_PROMPT_V2` contenant le texte de `SYSTEM_PROMPT_V2.md` (sans les backticks markdown).

---

## 🎯 Adaptations Recommandées

### Contexte Entreprise

Dans le SYSTEM_PROMPT_V2, remplacer:

```markdown
- Nous aidons les entreprises à [VALUE PROPOSITION]
- Notre différenciateur: [UN SEUL POINT FORT]
- Notre cliente idéal: [TYPE D'ENTREPRISE]
```

Par vos vraies infos:
- Value Prop: "automatiser leur service client avec des agents IA"
- Différenciateur: "réponses en moins de 2 minutes"
- Client idéal: "PME de 10-100 employés"

### Mots-clés Personnalisés

Dans le workflow (node 3), vous pouvez ajouter vos mots-clés:

**Pour Intent Detection:**
```javascript
DEMANDE_RDV: ['rdv', 'demo', ...], // Ajouter vos mots
```

**Pour BANT:**
```javascript
// Ajouter vos indicateurs de budget
if (body.includes('votre-mot')) {
  bantScore += 25;
  bantDetails.budget = true;
}
```

---

## 🔍 Checklist Avant Lancement

- [ ] Credentials Gmail OAuth2 configuré
- [ ] Variables d'environnement ajoutées
- [ ] SYSTEM_PROMPT_V2 copié dans variable
- [ ] Clé API Brevo valide
- [ ] Clé API LLM valide
- [ ] Webhook Slack testé
- [ ] Email agent vérifié (envoyeur autorisé)

---

## 📊 Métriques à Suivre

Dans n8n, aller dans **Executions** pour voir:

| Métrique | Description |
|----------|-------------|
| `detected_intent` | Intent du prospect |
| `bant_score` | Score qualification (0-100) |
| `qualification_level` | HOT / WARM / COLD |
| `urgency_level` | HIGH / NORMAL |
| `validation_issues` | Problèmes détectés |

---

## 🐛 Dépannage

### L'agent ne répond pas
1. Vérifier trigger Gmail ( executions actives)
2. Vérifier les filtres (peut-être filtré par erreur)

### Erreur LLM
1. Vérifier `LLM_API_URL`
2. Vérifier `LLM_API_KEY`
3. Vérifier `LLM_MODEL`

### Erreur Brevo
1. Vérifier `BREVO_API_KEY`
2. Vérifier `BREVO_DOMAIN`

### Emails non reçus
1. Vérifier dossier spam
2. Vérifier BCC si leads HOT
3. Vérifier headers threading

---

*Configuration pour SDR Agent V2*