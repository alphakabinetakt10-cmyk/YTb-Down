# YTb-Down
Téléchargeur vidéo 
YTb-Down/
│
├── 📂 frontend/                    (Application Next.js)
│   ├── 📂 app/
│   │   ├── layout.tsx              (Layout principal)
│   │   ├── page.tsx                (Page d'accueil)
│   │   ├── download/
│   │   │   └── page.tsx            (Page historique)
│   │   └── favicon.ico
│   │
│   ├── 📂 components/
│   │   ├── VideoDownloader.tsx      (Formulaire téléchargement)
│   │   ├── ProgressBar.tsx          (Barre de progression)
│   │   ├── DownloadHistory.tsx      (Historique)
│   │   ├── DropZone.tsx             (Drag & Drop)
│   │   └── ThemeProvider.tsx        (Thème sombre)
│   │
│   ├── 📂 styles/
│   │   ├── globals.css              (Styles globaux)
│   │   └── theme.ts                 (Thème Material-UI)
│   │
│   ├── 📂 types/
│   │   └── index.ts                 (Types TypeScript)
│   │
│   ├── 📂 utils/
│   │   ├── api.ts                   (Appels API)
│   │   └── constants.ts             (Constantes)
│   │
│   ├── .env.example                 (Exemple variables)
│   ├── .env.local                   (Variables locales - NE PAS commit)
│   ├── package.json                 (Dépendances)
│   ├── tsconfig.json                (Config TypeScript)
│   ├── next.config.js               (Config Next.js)
│   └── .gitignore
│
├── 📂 backend/                      (Serveur Express)
│   ├── 📂 routes/
│   │   ├── download.js              (Routes téléchargement)
│   │   ├── history.js               (Routes historique)
│   │   └── formats.js               (Routes formats)
│   │
│   ├── 📂 controllers/
│   │   ├── downloadController.js    (Logique téléchargement)
│   │   ├── historyController.js     (Logique historique)
│   │   └── formatController.js      (Logique formats)
│   │
│   ├── 📂 services/
│   │   ├── ytdlpService.js          (Service yt-dlp)
│   │   ├── ffmpegService.js         (Service FFmpeg)
│   │   └── storageService.js        (Gestion fichiers)
│   │
│   ├── 📂 middleware/
│   │   ├── errorHandler.js          (Gestion erreurs)
│   │   └── logger.js                (Logging)
│   │
│   ├── 📂 downloads/                (Dossier fichiers téléchargés)
│   │   └── .gitkeep
│   │
│   ├── .env.example
│   ├── .env                         (NE PAS commit)
│   ├── package.json
│   ├── server.js                    (Point d'entrée)
│   └── .gitignore
│
├── 📂 docker/
│   ├── Dockerfile.frontend
│   ├── Dockerfile.backend
│   └─�� .dockerignore
│
├── docker-compose.yml               (Docker Compose)
├── .gitignore                       (Global)
└── README.md                        (Documentation)
