# 🚀 Déploiement en Production - Guide Rapide

## Résumé des options recommandées

### Option 1: Solution complète managée (Recommandée pour démarrer)

**Backend:**
- **Google Cloud Run** (serverless, pay-per-use)
- **Cloud SQL PostgreSQL** (base de données managée)
- **Cloud Storage** pour S3 (ou AWS S3 directement)

**Frontend:**
- **Expo EAS Build** pour les builds iOS/Android
- **Soumission manuelle ou via EAS Submit** aux stores

**Coût estimé:** ~60-100€/mois au début

---

### Option 2: Solution économique (VPS)

**Backend + Base de données:**
- **VPS** (Hetzner, OVH, Scaleway) - 8-10€/mois
- PostgreSQL installé sur le VPS
- Docker pour containeriser l'API

**Storage:**
- AWS S3 ou équivalent

**Frontend:**
- Expo EAS Build (gratuit jusqu'à un certain seuil)

**Coût estimé:** ~15-25€/mois

---

## 🎯 Démarrage rapide - Google Cloud Run

### 1. Préparer le backend

```bash
cd Immo/immobilier-api

# Tester le build Docker localement
docker build -t immobilier-api .
docker run -p 8080:8080 immobilier-api

# Si OK, déployer
./deploy-cloud-run.sh
```

### 2. Configurer la base de données

1. Créer une instance Cloud SQL PostgreSQL
2. Noter l'IP/hostname et les credentials
3. Configurer les variables d'environnement dans Cloud Run

### 3. Configurer le frontend

1. Mettre à jour `appimmofront/eas.json` avec votre URL d'API
2. Installer EAS CLI: `npm install -g eas-cli`
3. Build: `eas build --platform all --profile production`

---

## 📝 Checklist minimale

### Backend
- [ ] Dockerfile créé ✅
- [ ] Variables d'environnement listées
- [ ] Base de données créée
- [ ] CORS configuré pour les domaines de production
- [ ] SSL/HTTPS activé
- [ ] Secrets stockés de manière sécurisée

### Frontend
- [ ] URL API mise à jour dans `eas.json`
- [ ] Compte Expo créé
- [ ] Compte développeur iOS (si iOS)
- [ ] Compte développeur Android (gratuit)

### Base de données
- [ ] Backup automatique configuré
- [ ] Migrations Flyway testées
- [ ] Credentials sécurisés

---

## 🔗 Fichiers créés

- `DEPLOYMENT_GUIDE.md` - Guide complet avec toutes les options
- `Immo/immobilier-api/Dockerfile` - Image Docker pour le backend
- `Immo/immobilier-api/docker-compose.yml` - Pour tester localement
- `Immo/immobilier-api/deploy-cloud-run.sh` - Script de déploiement GCP
- `appimmofront/DEPLOYMENT.md` - Guide spécifique au frontend
- `appimmofront/eas.json` - Configuration Expo EAS

---

## 📞 Prochaines étapes immédiates

1. **Choisir votre plateforme** (Cloud Run recommandé pour commencer)
2. **Créer un compte** sur la plateforme choisie
3. **Configurer la base de données** de production
4. **Tester le déploiement** du backend avec Docker
5. **Mettre à jour l'URL API** dans le frontend
6. **Build et tester** l'app mobile

---

## 💡 Astuce

Pour tester localement avant de déployer:

```bash
cd Immo/immobilier-api
docker-compose up
```

Cela lancera PostgreSQL et l'API dans des conteneurs Docker locaux.

