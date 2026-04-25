# 🚀 SDR Agent V2 - Documentation Complète

## Agent Commercial Autonome avec Skills Avancés

---

## 📑 TABLE DES MATIÈRES

1. [Vue d'ensemble](#vue-densemble)
2. [Architecture du Workflow](#architecture-du-workflow)
3. [Chapitres du Workflow](#chapitres-du-workflow)
4. [Skills Implémentés](#skills-implémentés)
5. [Configuration Requise](#configuration-requise)
6. [Installation](#installation)

---

## 1. VUE D'ENSEMBLE

L'**SDR Agent V2** est un agent commercial autonome qui:
- 📧 **Reçoit** les emails entrants via Gmail
- 🧠 **Analyse** le contexte (intent, qualification, urgence)
- 🤖 **Génère** des réponses personnalisées via LLM
- ✅ **Valide** les réponses avant envoi
- 📤 **Envoie** via Brevo avec threading

### Améliorations V2 vs V1:
| Feature | V1 | V2 |
|---------|----|----|
| Détection Intent | ❌ | ✅ |
| Qualification BANT | ❌ | ✅ |
| Détection Urgence | ❌ | ✅ |
| Multilingue | ❌ | ✅ |
| Validation Réponse | ❌ | ✅ |
| BCC leads HOT | ❌ | ✅ |

---

## 2. ARCHITECTURE DU WORKFLOW

```
📧 Gmail Poll 
    ↓
1️⃣ Filtrage Initial (Anti-boucle)
    ↓
2️⃣ Extraction & Parsing
    ↓
3️⃣ Skill Routing (Intent + BANT)
    ↓
    ├─→ [HUMAN] → 4a. Alerte Slack Qualifiée
    │
    └─→ [LLM] → 5. Build Prompt avec Skills
                  ↓
              6. LLM - Génération
                  ↓
              7. Parse Réponse
                  ↓
              8. Validation Réponse
                  ↓
                  ├─→ [ISSUE] → 9a. Alerte Revue
                  │
                  └─→ [OK] → 10. Construction Brevo
                              ↓
                          11. Envoi API
                              ↓
                          12. Log Succès
```

---

## 3. CHAPITRES DU WORKFLOW

### 📖 Chapitre 1: Filtrage Initial
**Node:** `1. Filtrage Initial`

**Fonction:** Anti-boucle infinie - Empêche l'agent de se répondre à lui-même

**Filtres:**
- Emails no-reply (no-reply@, noreply@, etc.)
- Emails internes (même domaine que l'agent)
- Headers Auto-Reply
- Mots spam détectés

---

### 📖 Chapitre 2: Extraction & Parsing
**Node:** `2. Extraction & Parsing`

**Fonction:** Nettoie et structure l'email pour le LLM

**Extractions:**
- Sujet nettoyé
- Corps sans HTML
- Métadonnées threading (Message-ID, In-Reply-To, References)
- Détection si réponse ou nouvel email
- Extraction du domaine

---

### 📖 Chapitre 3: Skill Routing
**Node:** `3. Skill Routing (Intent+BANT)`

**Fonction:** Analyse intelligente du contexte

**Skills:**
1. **Intent Detection** - 6 catégories
2. **Qualification BANT** - Score 0-100
3. **Urgence Detection** - High/Normal
4. **Langue Detection** - FR/EN/ES

---

### 📖 Chapitre 4: Routeur vers Humain
**Node:** `4. Routeur vers Humain`

**Fonction:** Routing intelligent basé sur l'intent

**Règles:**
- `DEMANDE_PRIX` → Humain
- `QUESTION_TECH` → Humain
- Autres → LLM

---

### 📖 Chapitre 5: Construction Prompt
**Node:** `5. Build Prompt avec Skills`

**Fonction:** Construit le prompt pour le LLM avec tout le contexte

**Inclut:**
- Score BANT détaillé
- Intent détecté
- Niveau d'urgence
- Langue
- Contexte spécifique selon intent

---

### 📖 Chapitre 6: LLM Génération
**Node:** `6. LLM - Génération Réponse`

**Fonction:** Appelle le LLM pour générer la réponse

**Configuration:**
- Temperature: 0.7
- Max tokens: 500
- Format réponse: JSON

---

### 📖 Chapitre 7: Parse Réponse
**Node:** `7. Parse Réponse LLM`

**Fonction:** Extrait le JSON de la réponse LLM

**Fallback:** Si JSON invalide, crée une réponse de urgence

---

### 📖 Chapitre 8: Validation Réponse
**Node:** `8. Validation Réponse`

**Fonction:** Quality check avant envoi

**Vérifications:**
- Sujet non vide
- Corps non vide (< 10 chars)
- Mots interdits (signatures IA)

---

### 📖 Chapitre 9: Envoi Brevo
**Nodes:** `10-12`

**Fonction:** Envoie l'email via Brevo API

**Features:**
- Threading email (In-Reply-To, References)
- BCC conditionnel pour leads HOT
- Headers de tracking personnalisés

---

## 4. SKILLS IMPLÉMENTÉS

### 🔥 SKILL 1: INTENT DETECTION

Détecte 6 types d'intents:

| Intent | Keywords | Action |
|--------|----------|--------|
| DEMANDE_RDV | rdv, demo, appel, meeting | Priorité HAUTE |
| DEMANDE_PRIX | prix, tarif, budget, devis | → Humain |
| QUESTION_TECH | api, intégration, webhook | → Humain si pointu |
| OBJECTION | trop cher, pas感兴趣 | Répondre différemment |
| DEMANDE_INFO | comment, pourquoi | Réponse directe |
| SPAM_SUSPECT | click here, winner | Ignorer |

---

### 📊 SKILL 2: QUALIFICATION BANT

Score de 0 à 100 basé sur 4 critères:

| Critère | Points | Keywords |
|---------|--------|----------|
| **Budget** | 25 | budget, tarif, prix, millier |
| **Authority** | 25 | ceo, directeur, manager, décision |
| **Need** | 25 | urgent, besoin, projet, problème |
| **Timeline** | 25 | asap, this week, deadline |

**Niveaux:**
- 🔥 HOT: 75-100 (réponse prioritaire)
- 🌡️ WARM: 50-74 (qualifier davantage)
- ❄️ COLD: 0-49 (créer de l'intérêt)

---

### ⚡ SKILL 3: URGENCE DETECTION

| Niveau | Keywords | Action |
|--------|----------|--------|
| HIGH | urgent, asap, emergency, today | Réponse rapide |
| NORMAL | (autres) | Réponse standard |

---

### 🌐 SKILL 4: MULTILINGUE

| Langue | Détection | Salutation |
|--------|-----------|------------|
| FR | Par défaut | "Bonjour" |
| EN | hello, hi, thanks | "Hello" |
| ES | hola, gracias | "Hola" |

---

### 🛡️ SKILL 5: ANTI-DÉTECTION

**Mots INTERDITS** (signatures IA):
- "je reste à votre disposition"
- "c'est avec plaisir"
- "en espérant que"
- "n'hésitez pas à"
- "accompagner"
- "ensemble"
- "transformer"
- "optimiser"

**Règles de style:**
- Pas de markdown
- Pas de listes
- Max 4 phrases par paragraphe
- Phrases de longueur variée

---

## 5. CONFIGURATION REQUISE

### Variables d'Environnement

```bash
# === CREDENTIALS ===
AGENT_EMAIL=agent@mondomaine.com
AGENT_NAME=Prénom Nom
ADMIN_EMAIL=admin@mondomaine.com
BREVO_DOMAIN=mondomaine.com

# === LLM ===
LLM_API_URL=https://api.votre-llm.com/v1/chat/completions
LLM_API_KEY=votre_api_key
LLM_MODEL=model-name

# === ALERTING ===
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/xxx

# === EMAIL (BREVO) ===
BREVO_API_KEY=xkeysib-votre-cle-api
```

### Credentials à configurer dans n8n:

1. **Gmail OAuth2** - `gmail_credentials`
   - Scope: gmail.readonly, gmail.send

---

## 6. INSTALLATION

### Step 1: Importer le workflow
1. Ouvrir n8n
2. Import `WORKFLOW_SDR_AGENT_V2.json`

### Step 2: Configurer les credentials
1. Gmail OAuth2
2. Variables d'environnement

### Step 3: Configurer le System Prompt
1. Copier le contenu de `SYSTEM_PROMPT_V2.md`
2. Créer une variable d'environnement `SYSTEM_PROMPT_V2`
3. Adapter le contexte entreprise

### Step 4: Activer le workflow
1. Activer le trigger Gmail
2. Tester avec un email entrant

---

## 📊 MÉTADONNÉES DE TRACKING

L'email envoyé inclut ces headers personnalisés:

```json
{
  "X-Qualification-Level": "HOT|WARM|COLD",
  "X-Intent": "DEMANDE_RDV|DEMANDE_PRIX|...",
  "X-Priority": "1|3",
  "X-Mailer": "Agent SDR v2.0"
}
```

---

## 🎯 CAS D'USAGE

### Cas 1: Prospect demande un prix
```
1. Skill Routing détecte: DEMANDE_PRIX
2. Routeur → Humain
3. Alerte Slack avec contexte BANT
4. Humain répond manuellement
```

### Cas 2: Prospect qualifié veut un RDV
```
1. Skill Routing: DEMANDE_RDV + BANT = HOT
2. LLM génère réponse avec créneaux
3. Validation OK
4. Envoi + BCC Admin
5. Log analytics
```

### Cas 3: Réponse à un email précédent
```
1. Extraction: is_reply = true
2. LLM génère réponse adaptée au contexte
3. Threading: In-Reply-To header
```

---

## 🔧 MAINTENANCE

###监控指标:
- Nombre d'emails traités
- Taux de transfert humain
- Score BANT moyen
- Temps de réponse

### Alertes Slack:
- ✅ Lead HOT détecté
- ⚠️ Réponseneeds revue
- 🚨 Erreur d'envoi

---

## 📝 CHANGELOG

### V2 (2026-04-25)
- Ajout skill routing (Intent + BANT)
- Ajout détection urgence
- Ajout multilingual
- Ajout validation réponse
- BCC conditionnel pour leads HOT

### V1 (2026-04-25)
- Version initiale
- Filtrage basique
- LLM simple

---

*Document généré pour SDR Agent V2*