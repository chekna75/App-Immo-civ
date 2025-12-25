# Guide de Déploiement en Production

Ce guide vous présente les différentes options pour mettre votre application en production, avec un backend Quarkus et un frontend React Native (Expo).

## 📋 Table des matières

1. [Backend Quarkus - Options de déploiement](#backend-quarkus)
2. [Frontend React Native - Options de déploiement](#frontend-react-native)
3. [Base de données PostgreSQL](#base-de-données)
4. [Architecture recommandée](#architecture-recommandée)
5. [Configuration des variables d'environnement](#variables-denvironnement)

---

## 🔧 Backend Quarkus - Options de déploiement

### Option 1: AWS (Recommandé pour scalabilité)

#### 1.1 AWS Elastic Beanstalk (Le plus simple)
- ✅ Déploiement automatisé
- ✅ Gestion de la scalabilité
- ✅ Monitoring intégré
- ✅ HTTPS/SSL gratuit

**Étapes:**
1. Créer un fichier `Dockerfile` (voir ci-dessous)
2. Installer AWS CLI
3. Créer une application Beanstalk
4. Déployer via CLI ou interface web

#### 1.2 AWS EC2 + Docker (Plus de contrôle)
- ✅ Contrôle total
- ✅ Meilleure performance
- ⚠️ Nécessite plus de configuration

#### 1.3 AWS Lambda (Si vous refactorisez en microservices)
- ✅ Pay-per-use
- ✅ Scalabilité automatique

### Option 2: Google Cloud Platform

#### 2.1 Google Cloud Run (Recommandé - Serverless)
- ✅ Pay-per-use
- ✅ Déploiement containerisé
- ✅ Scalabilité automatique
- ✅ HTTPS inclus

**Étapes:**
```bash
# Build de l'image Docker
docker build -t gcr.io/VOTRE_PROJECT_ID/immobilier-api .

# Push vers Google Container Registry
docker push gcr.io/VOTRE_PROJECT_ID/immobilier-api

# Déployer sur Cloud Run
gcloud run deploy immobilier-api \
  --image gcr.io/VOTRE_PROJECT_ID/immobilier-api \
  --platform managed \
  --region europe-west1 \
  --allow-unauthenticated
```

#### 2.2 Google App Engine
- ✅ Déploiement simplifié
- ✅ Gestion automatique

### Option 3: Heroku (Rapide pour démarrer)

**Avantages:**
- ✅ Déploiement très simple
- ✅ Add-ons PostgreSQL disponibles
- ✅ Gratuit pour commencer (avec limitations)

**Inconvénients:**
- ⚠️ Coût peut augmenter rapidement
- ⚠️ Performance limitée sur le plan gratuit

### Option 4: DigitalOcean App Platform

**Avantages:**
- ✅ Prix compétitifs
- ✅ Simple à configurer
- ✅ Intégration PostgreSQL facile

### Option 5: VPS (Hetzner, OVH, Scaleway, etc.)

**Avantages:**
- ✅ Prix très compétitifs
- ✅ Contrôle total
- ✅ Pas de vendor lock-in

**Inconvénients:**
- ⚠️ Configuration manuelle
- ⚠️ Maintenance serveur requise

---

## 📱 Frontend React Native - Options de déploiement

### Option 1: Expo Application Services (EAS) - Recommandé

**Pour les apps mobiles (iOS et Android):**

1. **Configuration EAS:**
```bash
cd appimmofront
npm install -g eas-cli
eas login
eas build:configure
```

2. **Build pour production:**
```bash
# Build Android
eas build --platform android --profile production

# Build iOS
eas build --platform ios --profile production
```

3. **Soumission aux stores:**
```bash
# Soumettre à Google Play
eas submit --platform android

# Soumettre à App Store
eas submit --platform ios
```

### Option 2: React Native CLI (Build local)

1. **Android:**
```bash
cd android
./gradlew assembleRelease
# APK dans: android/app/build/outputs/apk/release/
```

2. **iOS:**
- Ouvrir le projet dans Xcode
- Archiver et distribuer via App Store Connect

### Option 3: Expo Web (Si vous avez une version web)

```bash
expo build:web
# Déployer les fichiers dans /web-build/ sur votre serveur web
```

---

## 🗄️ Base de données PostgreSQL

### Option 1: Base de données managée (Recommandé)

#### AWS RDS
- ✅ Gestion automatisée
- ✅ Backups automatiques
- ✅ High availability
- ⚠️ Coût plus élevé

#### Google Cloud SQL
- ✅ Intégration facile avec Cloud Run
- ✅ Backups automatiques

#### Heroku Postgres
- ✅ Simple avec Heroku
- ✅ Backups inclus

#### DigitalOcean Managed Databases
- ✅ Prix compétitifs
- ✅ Simple à configurer

### Option 2: PostgreSQL sur VPS

**Configuration recommandée:**
- Au moins 2GB RAM
- SSD storage
- Backups automatiques (pg_dump + cron)
- Configuration de sécurité

---

## 🏗️ Architecture recommandée

### Architecture complète (Production-ready)

```
┌─────────────────┐
│  Mobile App     │ (iOS/Android via App Store / Play Store)
│  React Native   │
└────────┬────────┘
         │ HTTPS
         │
┌────────▼────────┐
│  CDN /          │ (Cloudflare, CloudFront, etc.)
│  Load Balancer  │
└────────┬────────┘
         │
┌────────▼─────────────────────────┐
│  Backend Quarkus                  │
│  - Cloud Run / Elastic Beanstalk  │
│  - Auto-scaling                   │
│  - Health checks                  │
└────────┬──────────────────────────┘
         │
    ┌────┴────┬──────────────┐
    │         │              │
┌───▼───┐ ┌──▼───┐    ┌─────▼─────┐
│PostgreSQL│ │ AWS S3 │  │ Firebase │
│ Managed │ │  (Files)│  │(Push Notif)│
└────────┘ └────────┘  └───────────┘
```

### Configuration minimale pour commencer

1. **Backend:** Google Cloud Run ou AWS Elastic Beanstalk
2. **Base de données:** Managed PostgreSQL (Cloud SQL ou RDS)
3. **Storage:** AWS S3 pour les images
4. **Mobile:** EAS Build pour les apps
5. **CDN:** Cloudflare (gratuit pour commencer)

---

## 🔐 Variables d'environnement - Configuration Production

### Backend (Quarkus)

```bash
# Base de données
DB_USERNAME=votre_user_prod
DB_PASSWORD=votre_mot_de_passe_securise
DB_URL=jdbc:postgresql://votre-db-host:5432/immobilier_prod

# JWT
JWT_PRIVATE_KEY_LOCATION=/path/to/privateKey.pem
JWT_PUBLIC_KEY_LOCATION=/path/to/publicKey.pem
JWT_ISSUER=immobilier-prod

# Stripe
STRIPE_SECRET_KEY=sk_live_...
STRIPE_PUBLISHABLE_KEY=pk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...

# AWS S3
AWS_S3_REGION=eu-north-1
AWS_S3_BUCKET=app-immo-prod
AWS_S3_ACCESS_KEY=AKIA...
AWS_S3_SECRET_KEY=...

# Firebase
FIREBASE_CREDENTIALS_PATH=/path/to/firebase-credentials.json
FIREBASE_PROJECT_ID=app-immo-notifications

# SMS
SMS_API_KEY=votre_cle_production

# Application
APP_BASE_URL=https://api.votredomaine.com

# CORS (ajouter vos domaines de production)
QUARKUS_HTTP_CORS_ORIGINS=https://app.votredomaine.com,https://votredomaine.com
```

### Frontend (React Native)

Mettre à jour `config/ApiConfig.js`:
```javascript
BASE_URL: __DEV__ 
  ? 'http://192.168.1.158:8080'
  : 'https://api.votredomaine.com', // URL de production
```

---

## 📝 Checklist de déploiement

### Avant le déploiement

- [ ] Toutes les variables d'environnement configurées
- [ ] Base de données migrée (Flyway)
- [ ] Tests passés
- [ ] Clés JWT générées pour la production
- [ ] Certificats SSL/HTTPS configurés
- [ ] Backups de base de données configurés
- [ ] Monitoring configuré
- [ ] Logs centralisés (CloudWatch, Stackdriver, etc.)
- [ ] CORS configuré pour les domaines de production
- [ ] Secrets stockés de manière sécurisée (AWS Secrets Manager, etc.)

### Backend

- [ ] Application buildée (`./mvnw clean package`)
- [ ] Dockerfile créé et testé localement
- [ ] Image Docker pushée vers le registry
- [ ] Variables d'environnement configurées dans la plateforme
- [ ] Health checks fonctionnels
- [ ] Endpoints Swagger désactivés en production (optionnel mais recommandé)

### Frontend

- [ ] API URL mise à jour pour la production
- [ ] Build de production créé (EAS ou CLI)
- [ ] Application testée sur appareil réel
- [ ] Soumission aux stores préparée (iOS: App Store Connect, Android: Google Play Console)

---

## 🚀 Démarrage rapide - Google Cloud Run (Backend)

### 1. Préparer le Dockerfile

Créer `Immo/immobilier-api/Dockerfile` (voir section Dockerfile)

### 2. Build et déploiement

```bash
cd Immo/immobilier-api

# Build local (test)
docker build -t immobilier-api .

# Test local
docker run -p 8080:8080 \
  -e DB_URL=jdbc:postgresql://host:5432/db \
  -e DB_USERNAME=user \
  -e DB_PASSWORD=pass \
  immobilier-api

# Build et push vers GCR
gcloud builds submit --tag gcr.io/VOTRE_PROJECT_ID/immobilier-api

# Déployer sur Cloud Run
gcloud run deploy immobilier-api \
  --image gcr.io/VOTRE_PROJECT_ID/immobilier-api \
  --platform managed \
  --region europe-west1 \
  --allow-unauthenticated \
  --set-env-vars "DB_URL=jdbc:postgresql://...",DB_USERNAME=...,DB_PASSWORD=...
```

---

## 🔍 Monitoring et observabilité

### À configurer en production:

1. **Health Checks:** `/health` endpoint (déjà configuré)
2. **Metrics:** Activer Quarkus Metrics
3. **Logs:** Centraliser avec CloudWatch, Stackdriver, ou ELK
4. **Alertes:** Configurer des alertes sur:
   - Erreurs HTTP 5xx
   - Latence élevée
   - Taux d'erreur
   - Utilisation CPU/Memory

---

## 💰 Estimation des coûts (approximative)

### Option économique (VPS + PostgreSQL self-hosted)
- VPS: ~5-10€/mois
- Storage S3: ~1-5€/mois
- Firebase: Gratuit (jusqu'à un certain seuil)
- **Total: ~10-20€/mois**

### Option managée (Google Cloud / AWS)
- Backend (Cloud Run / Beanstalk): ~20-50€/mois
- PostgreSQL managé: ~30-80€/mois
- Storage S3: ~5-20€/mois
- CDN: ~5-15€/mois
- **Total: ~60-165€/mois**

---

## 📞 Prochaines étapes

1. Choisir votre plateforme de déploiement
2. Créer les fichiers Docker nécessaires
3. Configurer la base de données de production
4. Déployer le backend
5. Mettre à jour la configuration du frontend
6. Build et soumettre les apps mobiles

