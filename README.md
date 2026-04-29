# Suivi des Prix Crypto

## 📱 Aperçu

**Crypto Prices** est une application mobile moderne construite avec **Expo** et **React Native** qui fournit un suivi en temps réel des prix des cryptomonnaies. L'application récupère des données en direct depuis l'**API CoinLore** et affiche une liste complète des cryptomonnaies avec leurs prix actuels, rangs sur le marché et variations sur 7 jours.

## ✨ Fonctionnalités Principales

- **Liste des Cryptomonnaies en Direct** : Liste défilante affichant :
  - Rang sur le marché (#1, #2, etc.)
  - Nom et symbole de la cryptomonnaie
  - Prix actuel en USD
  - Variation sur 7 jours en pourcentage (codée par couleur : 🟢 vert pour les gains, 🔴 rouge pour les pertes)
- **Actualisation par Glissement** : Actualisez facilement les prix avec un simple geste
- **États de Chargement & Erreur** : UX fluide avec indicateurs de chargement, messages d'erreur et fonctionnalité de retry
- **Mode Sombre/Clair** : Support automatique des thèmes avec palette de couleurs personnalisée
- **Prêt pour le Backend** : Serveur tRPC avec Drizzle ORM (MySQL) pour les futures fonctionnalités comme les favoris/listes de surveillance
- **Multiplateforme** : Support iOS, Android et Web

## 🖥️ Stack Technique

| Catégorie | Technologies |
|-----------|--------------|
| **Framework** | Expo SDK 54, React Native 0.81, React 19 |
| **Routage** | Expo Router (basé sur les fichiers) |
| **Styling** | NativeWind (Tailwind CSS) + Thème Personnalisé |
| **Récupération de Données** | React Query (TanStack Query) + Axios |
| **API** | tRPC (RPC TypeScript) + API CoinLore |
| **Base de Données** | Drizzle ORM + MySQL |
| **Navigation** | React Navigation (Onglets Inférieurs) |
| **Animations** | React Native Reanimated |
| **État** | React Context + AsyncStorage |
| **Outils Dev** | TypeScript, ESLint, Vitest |

## 📂 Structure du Projet

```
crypto-price-tracker/
├── app/                 # Écrans & layouts Expo Router
├── components/          # Composants UI réutilisables (CryptoCard, etc.)
├── hooks/              # Hooks React personnalisés
├── lib/                # Utilitaires & helpers
├── server/             # API backend tRPC
├── drizzle/            # Schéma DB & migrations
├── assets/             # Images, icônes, écrans de démarrage
├── constants/          # Constantes de l'app
└── shared/             # Code partagé (web/mobile)
```

## 🚀 Démarrage Rapide

### Prérequis
- Node.js 20+
- pnpm (recommandé)
- Expo CLI : `npm install -g @expo/cli`

### Installation
```bash
cd crypto-price-tracker
pnpm install
```

### Développement
```bash
# Démarre le serveur dev (Metro + tRPC backend)
pnpm dev
```

Ouvrez dans **Expo Go** (iOS/Android) ou navigateur (`http://localhost:8081`).

### Build & Déploiement
```bash
# Builds Android/iOS
pnpm android
pnpm ios

# Serveur Production
pnpm build
pnpm start
```

## 🔗 Intégration API

**Source de Données Principale** : [API CoinLore Tickers](https://api.coinlore.net/api/tickers/)
```
GET https://api.coinlore.net/api/tickers/?start=0&limit=100
```
Retourne les 100 meilleures cryptomonnaies avec prix en temps réel et variations sur 7 jours.

## 🎨 Système de Design

- **Couleur Principale** : `#0a7ea4` (Bleu/Turquoise)
- **Portrait Prioritaire** : Optimisé pour une utilisation à une main
- **UI Basée sur Cartes** : Cartes de cryptomonnaies propres avec ombres subtiles
- **Responsive** : Support tablette (iOS)

Voir [design.md](design.md) pour les spécifications détaillées.

## 📈 Fonctionnalités Futures (depuis TODO)

- [x] Liste principale des cryptomonnaies & intégration API
- [x] Mode sombre & animations
- [ ] Favoris/liste de surveillance utilisateur (nécessite auth)
- [ ] Graphiques de prix & données historiques
- [ ] Notifications pour alertes de prix
- [ ] Suivi de portefeuille

## 🐛 Dépannage

- **Problèmes Metro bundler** : `pnpm dev:metro`
- **Serveur tRPC dev** : `pnpm dev:server`
- **Base de Données** : Définir `DATABASE_URL` pour les migrations Drizzle (`pnpm db:push`)
- **Code QR** : `pnpm qr` (pour partage Expo Go)



