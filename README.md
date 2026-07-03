# Atelier des Tâches — version simple (1 fichier)

Un seul fichier, `index.html`, qui contient toute l'application. Tout le
monde ouvre le même lien et voit les mêmes tâches, en direct.

## Étape 1 — Créer une base de données gratuite (5 minutes)

1. Allez sur [supabase.com](https://supabase.com) → **Start your project**
   → créez un compte gratuit (pas de carte bancaire).
2. **New project** → donnez-lui un nom (ex. "mariage-maxime-bethany") →
   choisissez un mot de passe (notez-le, pas besoin de le retenir après) →
   **Create new project**. Patientez ~1 minute que le projet démarre.
3. Une fois dans le projet, cliquez sur **SQL Editor** dans le menu de
   gauche → **New query**, puis collez ce bloc en entier et cliquez **Run** :

```sql
create table responsables (
  id text primary key,
  name text not null,
  role text,
  color text default '#B8935F',
  created_at timestamptz default now()
);
alter table responsables disable row level security;

create table tasks (
  id uuid primary key default gen_random_uuid(),
  title text not null,
  description text,
  category text default 'autre',
  due_date date,
  due_time time,
  priority text default 'normale',
  status text default 'a_faire',
  main_responsible text,
  participants text[] default '{}',
  budget numeric,
  provider text,
  links jsonb default '[]',
  attachments jsonb default '[]',
  comments jsonb default '[]',
  history jsonb default '[]',
  created_at timestamptz default now()
);
alter table tasks disable row level security;

create table notifications (
  id uuid primary key default gen_random_uuid(),
  user_id text not null,
  message text not null,
  task_id uuid,
  read boolean default false,
  created_at timestamptz default now()
);
alter table notifications disable row level security;

alter publication supabase_realtime add table tasks;
alter publication supabase_realtime add table responsables;
alter publication supabase_realtime add table notifications;
```

   C'est normal si ça prend 2 secondes. Si un message d'erreur apparaît en
   rouge disant qu'une table existe déjà, c'est que vous avez lancé le
   script deux fois — ignorez-le.

## Étape 2 — Récupérer vos deux codes de connexion

1. Toujours dans votre projet Supabase, allez dans **Project Settings**
   (l'icône ⚙️ en bas à gauche) → **API**.
2. Vous voyez deux informations à copier :
   - **Project URL** (ressemble à `https://abcdefgh.supabase.co`)
   - **anon public** (une longue clé qui commence par `eyJ...`)

## Étape 3 — Coller ces deux valeurs dans le fichier

1. Ouvrez `index.html` avec un éditeur de texte simple (Bloc-notes sur
   Windows, TextEdit en mode texte brut sur Mac, ou VS Code si vous en avez
   un).
2. Tout en haut du fichier, cherchez ces deux lignes (vers la ligne 15) :

```js
const SUPABASE_URL = 'COLLEZ_VOTRE_URL_SUPABASE_ICI';
const SUPABASE_ANON_KEY = 'COLLEZ_VOTRE_CLE_ANON_ICI';
```

3. Remplacez le texte entre guillemets par vos deux valeurs de l'étape 2 :

```js
const SUPABASE_URL = 'https://abcdefgh.supabase.co';
const SUPABASE_ANON_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...';
```

4. Enregistrez le fichier.

## Étape 4 — Mettre le site en ligne

Le plus simple, sans compte GitHub :

1. Allez sur [app.netlify.com/drop](https://app.netlify.com/drop)
2. Glissez-déposez le fichier `index.html` directement dans la page
3. Netlify vous donne un lien tout de suite (ex. `https://joyeux-mariage-123.netlify.app`)

C'est ce lien que vous partagez avec les mariés, les témoins et les
prestataires. Chacun l'ouvre dans son navigateur, choisit son nom en haut
("Je suis : ...") et voit les mêmes tâches que vous, mises à jour en direct.

Vous pouvez aussi héberger ce fichier ailleurs si vous préférez (Vercel,
GitHub Pages, ou même l'envoyer par e-mail et l'ouvrir directement dans un
navigateur) — c'est un fichier autonome, il n'a besoin de rien d'autre pour
fonctionner que d'une connexion internet.

## Ce que ça fait

- Tableau de bord, liste de tâches, vue Kanban (glisser-déposer), "Mes
  tâches", gestion des responsables.
- Historique automatique de chaque tâche (qui a fait quoi, et quand).
- Notifications quand une tâche est attribuée ou terminée.
- Tout le monde voit les mêmes données instantanément, sans recharger la
  page.

## À savoir

- Il n'y a pas de vrais comptes avec mot de passe : n'importe qui ayant le
  lien peut voir et modifier les tâches. C'est volontairement simple —
  adapté à un usage familial/entre prestataires de confiance, pas à des
  données sensibles.
- Si un jour vous voulez ajouter de vrais comptes séparés par personne,
  cela demande une version plus avancée (dites-le-moi).
