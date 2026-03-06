# Portfolio - Anzouan Gomis Thony Axel

Portfolio personnel moderne (Angular + Django REST Framework) pour un étudiant en L3 Computer Science.

## Structure

- **Frontend** : `frontend/` — Angular (standalone components)
- **Backend** : `backend/` — Django + Django REST Framework

## Prérequis

- **Node.js** 18+ et **npm**
- **Python** 3.10+ et **pip**
- (Optionnel) **venv** pour l’environnement virtuel Python

---

## Lancer le backend (Django)

```bash
cd backend
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate      # Linux / macOS
pip install -r requirements.txt
python manage.py migrate
python manage.py init_portfolio   # Crée le profil et les compétences par défaut
python manage.py runserver
```

Le serveur API est disponible sur **http://127.0.0.1:8000/**.

- **Admin** : http://127.0.0.1:8000/admin/
- **Documentation API (Swagger)** : http://127.0.0.1:8000/api/
- **Profil** : http://127.0.0.1:8000/api/v1/profile/
- **Projets** : http://127.0.0.1:8000/api/v1/projects/
- **Compétences** : http://127.0.0.1:8000/api/v1/skills/
- **Contact (POST)** : http://127.0.0.1:8000/api/v1/contacts/create/

---

## Lancer le frontend (Angular)

```bash
cd frontend
npm install
ng serve
```

L’application est disponible sur **http://localhost:4200/**.

---

## Connexion frontend ↔ backend

1. Le frontend appelle l’API via l’URL définie dans `frontend/src/environments/environment.ts` :
   - `apiUrl: 'http://127.0.0.1:8000/api/v1'`
   - `backendUrl: 'http://127.0.0.1:8000'` (pour les médias : CV, photo)

2. **CORS** est activé côté Django (`django-cors-headers`) pour autoriser les requêtes depuis `http://localhost:4200`.

3. En **production**, adapte `environment.ts` (ou `environment.prod.ts`) avec l’URL réelle de ton API et configure `ALLOWED_HOSTS` et `CORS_ALLOWED_ORIGINS` dans Django.

---

## Mise à jour du contenu

- **Profil** (nom, titre, email, à propos, CV, GitHub, LinkedIn) : via l’admin Django → http://127.0.0.1:8000/admin/ → **Portfolio** → **Profiles**.
- **Compétences** : **Portfolio** → **Skills**.
- **Projets** : **Portfolio** → **Projects** (titre, description, image URL, lien GitHub, technologies séparées par des virgules).
- **Messages de contact** : enregistrés après envoi du formulaire ; tu peux les consulter dans **Portfolio** → **Contacts**.

---

## Fonctionnalités

- **Accueil** : photo (ou initiale), nom, titre, bouton CV
- **À propos** : texte de présentation, compétences, liens GitHub / LinkedIn
- **Projets** : cartes avec image, description, technologies, lien GitHub (données depuis l’API)
- **Contact** : formulaire (nom, email, objet, message) envoyé à l’API Django
- **Dark mode** : bouton dans le header, préférence enregistrée en local
- **Responsive** : mobile, tablette, desktop

---

## Créer un superutilisateur (admin Django)

```bash
cd backend
python manage.py createsuperuser
```

Puis ouvre http://127.0.0.1:8000/admin/ et connecte-toi.
