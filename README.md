# VoiceAI MG

Application mobile de traduction vocale intelligente en temps réel pour Malagasy, Français, Anglais et langues extensibles.

## 🎯 Objectif

VoiceAI MG permet de :

- écouter une voix en direct ;
- transcrire automatiquement l'audio ;
- traduire naturellement avec IA ;
- générer une voix naturelle ;
- restituer l'audio avec une latence cible inférieure à 2 secondes.

## 🛠️ Stack technique

### Mobile

- React Native 0.74.5
- Expo SDK 51
- TypeScript
- React Navigation
- Zustand
- Expo AV (enregistrement audio)

### Backend

- FastAPI
- Python 3.12+
- WebSocket temps réel
- PostgreSQL
- SQLAlchemy
- JWT Authentication
- OpenAI Integration

### IA / Audio

- OpenAI Whisper pour STT
- OpenAI GPT-4o-mini pour traduction contextuelle
- OpenAI TTS pour synthèse vocale

## 📁 Structure

```text
VoiceAI-MG/
├── backend/
│   ├── app/
│   │   ├── api/          # Endpoints REST
│   │   ├── auth/         # Authentification JWT
│   │   ├── core/         # Configuration
│   │   ├── db/           # Base de données
│   │   ├── models/       # Modèles SQLAlchemy
│   │   ├── schemas/      # Schémas Pydantic
│   │   ├── services/     # Services IA
│   │   └── websocket/    # WebSocket temps réel
│   ├── alembic/          # Migrations DB
│   ├── Dockerfile
│   └── requirements.txt
├── mobile/
│   ├── src/
│   │   ├── components/   # Composants UI
│   │   ├── config/       # Configuration API
│   │   ├── hooks/        # Hooks React (audio, traduction)
│   │   ├── navigation/   # Navigation
│   │   ├── screens/      # Écrans
│   │   ├── services/     # Services WebSocket
│   │   ├── store/        # État global (Zustand)
│   │   ├── types/        # Types TypeScript
│   │   └── utils/        # Utilitaires
│   ├── app.json
│   ├── metro.config.js
│   └── package.json
├── docker-compose.yml
├── .env.example
└── README.md
```

## 🚀 Démarrage rapide

### Prérequis

- Python 3.12+
- Node.js 18+
- PostgreSQL 16+ (optionnel avec Docker)
- Redis 7+ (optionnel avec Docker)

### Option 1: Docker (recommandé)

```bash
# Cloner le projet
git clone <repository-url>
cd Projetvoice

# Copier la configuration
cp .env.example .env

# Démarrer tous les services
docker compose up --build
```

### Option 2: Manuel

#### Backend

```bash
cd backend

# Créer l'environnement virtuel
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# Linux/Mac
source .venv/bin/activate

# Installer les dépendances
pip install -r requirements.txt

# Configurer la base de données
# Optionnel: Créer les migrations
alembic revision --autogenerate -m "Initial migration"
alembic upgrade head

# Démarrer le serveur
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

#### Mobile

```bash
cd mobile

# Installer les dépendances
npm install

# Démarrer Expo
npx expo start --clear
```

## 🔧 Configuration

### Backend (.env)

```env
APP_NAME="VoiceAI MG"
ENVIRONMENT=development
DATABASE_URL=postgresql+psycopg://voiceai:voiceai@localhost:5432/voiceai
JWT_SECRET_KEY=votre-clé-secrète-32-caractères-minimum
OPENAI_API_KEY=votre-clé-openai
STT_PROVIDER=openai  # ou mock
TRANSLATION_PROVIDER=openai  # ou mock
TTS_PROVIDER=openai  # ou mock
```

### Mobile (app.json)

Les URLs sont configurées dans `src/config/api.ts` :
- Développement: `http://localhost:8000`
- Production: Variable d'environnement `EXPO_PUBLIC_API_URL`

## 📡 API Endpoints

### REST API

- `POST /api/v1/auth/register` - Inscription
- `POST /api/v1/auth/login` - Connexion
- `GET /health` - Health check

### WebSocket

```text
ws://localhost:8000/ws/translate?token=<JWT_TOKEN>
```

Message client → serveur :

```json
{
  "type": "audio_chunk",
  "sessionId": "session-123",
  "sourceLanguage": "mg",
  "targetLanguage": "fr",
  "audioBase64": "base64_encoded_audio",
  "partialText": null
}
```

Message serveur → client :

```json
{
  "type": "translation_result",
  "transcript": "Manao ahoana tompoko",
  "translation": "Bonjour monsieur, comment allez-vous aujourd'hui ?",
  "audioBase64": "base64_encoded_audio"
}
```

## 🧪 Tests

### Backend

```bash
cd backend
pytest
```

### Mobile

```bash
cd mobile
npm run typecheck
```

## 🔒 Sécurité

- ✅ JWT Authentication implémenté
- ✅ Validation des tokens dans WebSocket
- ✅ CORS configuré
- ✅ Hashage des mots de passe avec bcrypt
- ✅ Validation des entrées
- ⚠️  HTTPS requis en production
- ⚠️  Rate limiting à ajouter pour la production

## 📈 Roadmap MVP

- ✅ Phase 1 : Authentification, traduction vocale simple
- ✅ Phase 2 : WebSocket temps réel, TTS
- 🔄 Phase 3 : Historique des traductions
- ⏳ Phase 4 : Mode offline, suppression bruit
- ⏳ Phase 5 : Modèle spécialisé Malagasy

## 🐛 Dépannage

### Erreur "JWT_SECRET_KEY must be set"

Assurez-vous d'avoir une clé JWT secrète d'au moins 32 caractères dans votre fichier `.env`.

### Erreur WebSocket "Token invalide"

Vérifiez que le token est passé en paramètre : `ws://localhost:8000/ws/translate?token=YOUR_TOKEN`

### Mobile ne se connecte pas au backend

1. Vérifiez que le backend tourne sur `http://localhost:8000`
2. Vérifiez les CORS dans la configuration backend
3. Sur émulateur Android, utilisez `http://10.0.2.2:8000` au lieu de `localhost`

### Permission microphone refusée

- Android : Vérifiez les permissions dans `app.json`
- iOS : Vérifiez `Info.plist` pour `NSMicrophoneUsageDescription`

## 📝 Notes de développement

### Backend refactorisé

- Configuration sécurisée avec validation
- Authentification JWT complète
- WebSocket avec authentification
- Service IA avec fallback en mode mock
- Logging structuré
- Health check avec vérification DB

### Mobile refactorisé

- Dépendances stabilisées (Expo SDK 51)
- Configuration centralisée
- WebSocket avec reconnexion automatique
- Enregistrement audio réel avec expo-av
- Gestion d'erreurs robuste
- Indicateurs de connexion UI

## 🤝 Contribution

1. Fork le projet
2. Créer une branche (`git checkout -b feature/AmazingFeature`)
3. Commit (`git commit -m 'Add AmazingFeature'`)
4. Push (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## 📄 Licence

Ce projet est sous licence MIT.
