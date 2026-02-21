# PatientFlow

Un système professionnel de gestion hospitalière construit avec Django pour gérer efficacement les dossiers patients, l'authentification des utilisateurs et les opérations administratives.

## 🎯 Caracéristiques

✅ **Authentification sécurisée** - Système de connexion/déconnexion avec Django Auth  
✅ **Gestion des patients** - Créer, consulter, modifier et supprimer les dossiers patients  
✅ **Tableau de bord** - Vue d'ensemble rapide du nombre total de patients  
✅ **Panneau d'administration** - Django Admin pour la gestion avancée  
✅ **Base de données** - SQLite avec schéma et migrations appropriées  
✅ **Interface Bootstrap** - Design responsive et moderne  

## 📁 Structure du projet

```
hospital/
├── patients/
│   ├── views/                    # Vues séparées par domaine (architecture pro)
│   │   ├── __init__.py
│   │   ├── auth_views.py         # Authentification
│   │   ├── dashboard_views.py    # Tableau de bord
│   │   └── patient_views.py      # CRUD patients
│   ├── models.py                 # Modèles de données
│   ├── urls.py                   # Routes API
│   ├── admin.py                  # Configuration Admin
│   └── migrations/               # Migrations de base de données
│
├── hospital/                      # Configuration Django
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── templates/                     # Fichiers HTML
│   ├── base.html                 # Template de base
│   ├── login.html                # Page de connexion
│   ├── dashboard.html            # Tableau de bord
│   └── patients/
│       ├── create.html           # Formulaire création patient
│       ├── list.html             # Liste des patients
│       └── update.html           # Formulaire modification patient
│
├── .gitignore                     # Fichiers à ignorer
├── manage.py                      # Commandes Django
├── requirements.txt               # Dépendances Python
└── README.md                      # Ce fichier
```

## 🚀 Installation

### Prérequis
- Python 3.8+
- pip (gestionnaire de paquets Python)

### Étapes d'installation

1. **Cloner le repository**
```bash
git clone https://github.com/tonusername/PatientFlow.git
cd PatientFlow
```

2. **Créer un environnement virtuel** (recommandé)
```bash
python -m venv venv
source venv/bin/activate  # Sur Windows: venv\Scripts\activate
```

3. **Installer les dépendances**
```bash
pip install -r requirements.txt
```

4. **Appliquer les migrations**
```bash
python manage.py migrate
```

5. **Créer un superutilisateur (administrateur)**
```bash
python manage.py createsuperuser
```

6. **Lancer le serveur de développement**
```bash
python manage.py runserver
```

Le serveur sera accessible à: **http://127.0.0.1:8000/**

## 📱 Utilisation

Une fois le serveur lancé, vous pouvez accéder à:

| Page | URL | Description |
|------|-----|-------------|
| 🔑 Connexion | http://localhost:8000/login/ | Page de connexion |
| 📊 Tableau de bord | http://localhost:8000/ | Aperçu général |
| 👥 Liste des patients | http://localhost:8000/patients/ | Tous les patients |
| ➕ Ajouter patient | http://localhost:8000/patients/add/ | Créer un nouveau patient |
| 🔧 Admin Django | http://localhost:8000/admin/ | Gestion avancée |

### Identifiants par défaut
```
Nom d'utilisateur: admin
Mot de passe: admin123
```

⚠️ **IMPORTANT:** Changer le mot de passe après la première connexion!

## 🔒 Sécurité

Avant de déployer en production:

1. **Modifier la clé secrète** dans `hospital/settings.py`
2. **Définir `DEBUG = False`**
3. **Utiliser une base de données PostgreSQL** au lieu de SQLite
4. **Configurer `ALLOWED_HOSTS`** correctement
5. **Activer HTTPS**

## 🛠️ Technologies utilisées

| Technologie | Version | Utilisation |
|-------------|---------|------------|
| Django | 6.0.2 | Framework Web |
| Python | 3.13+ | Langage |
| SQLite | - | Base de données |
| Bootstrap | 5.3 | Styles CSS |
| HTML5 | - | Balisage |

## 📚 Commandes Django utiles

```bash
# Créer les migrations après modification de models.py
python manage.py makemigrations

# Appliquer les migrations
python manage.py migrate

# Démarrer le shell Python avec Django
python manage.py shell

# Collecter les fichiers statiques
python manage.py collectstatic

# Vérifier les problèmes de configuration
python manage.py check

# Créer un nouvel administrateur
python manage.py createsuperuser
```

## 🎓 Architecture professionnelle

Ce projet suit les bonnes pratiques de l'industrie:

✅ **Séparation des vues par domaine** - Chaque type de vue dans son fichier  
✅ **Modèles clairement définis** - ORM Django bien utilisé  
✅ **Templates hérités** - Structures DRY (Don't Repeat Yourself)  
✅ **Gestion des erreurs** - Try/except pour les opérations sensibles  
✅ **Authentification sécurisée** - Utilisation des décorateurs @login_required  
✅ **URL patterns organisés** - Routes RESTful  

## 🚦 Roadmap future

- [ ] API REST avec Django REST Framework
- [ ] Tests unitaires avec pytest
- [ ] Système de permissions avancé
- [ ] Graphiques de statistiques
- [ ] Export en PDF
- [ ] Notifications par email
- [ ] Authentification à deux facteurs
- [ ] Historique des modifications

## 🤝 Contribution

Les contributions sont bienvenues! Pour contribuer:

1. Forker le projet
2. Créer une branche (`git checkout -b feature/AmazingFeature`)
3. Commiter vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Pousser vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## 📄 Licence

Ce projet est sous license MIT. Voir le fichier `LICENSE` pour plus de détails.

## 👨‍💻 Auteur

**[Votre Nom]**
- GitHub: [@tonusername](https://github.com/tonusername)
- Email: votre.email@example.com

---

**Créé avec ❤️ pour la gestion hospitalière efficace**
