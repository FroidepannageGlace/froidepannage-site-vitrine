# GUIDE DÉPLOIEMENT — Site vitrine sur OVH
# livraison-glacons-marseille.fr
# ============================================================

## CONTENU DE CE PACKAGE
- index.html     → Votre site vitrine complet
- .htaccess      → Sécurité + HTTPS automatique

## ÉTAPES SUR OVH

### 1. Créer le domaine
- Connectez-vous sur ovh.com
- Commandez : livraison-glacons-marseille.fr
- Choisissez un hébergement Web avec SSL inclus

### 2. Uploader les fichiers
- OVH → Hébergement → Gestionnaire de fichiers
- Allez dans : www/
- Supprimez le index.html par défaut d'OVH
- Uploadez : index.html + .htaccess

### 3. Activer le SSL gratuit
- OVH → Hébergement → Certificat SSL
- Choisissez "Let's Encrypt" → Gratuit
- Validez → actif en quelques minutes

### 4. Tester
- Ouvrez https://livraison-glacons-marseille.fr
- Vérifiez le cadenas HTTPS ✅
- Testez le formulaire de commande

## LIEN VERS L'APP PWA
Une fois l'app déployée sur Vercel, ajoutez le lien
dans le site vitrine pour diriger les clients vers l'app :
→ https://app.livraison-glacons-marseille.fr

© 2025 Froidepannagebar — 9 Imp. Tontini, 13012 Marseille
