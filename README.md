# API Quizz - JSON Server

API REST pour gérer des quiz avec questions et réponses, basée sur json-server.

## Structure de la base de données

La base de données contient 3 collections liées :
- **quizz** : Les quiz
- **questions** : Les questions liées à un quiz via `quizzId`
- **answers** : Les réponses liées à une question via `questionId`

## Lancer l'API avec Docker

### Prérequis
- Docker installé sur votre machine

### Commande de lancement

```bash
docker run -p 3000:80 -v $(pwd)/db.json:/data/db.json clue/json-server
```

L'API sera accessible sur `http://localhost:3000`

### Options supplémentaires

Lancer en mode détaché (arrière-plan) :
```bash
docker run -d -p 3000:80 -v $(pwd)/db.json:/data/db.json --name api-quizz clue/json-server
```

Arrêter le container :
```bash
docker stop api-quizz
```

## Endpoints disponibles

### Quiz

#### Récupérer tous les quiz
```bash
GET http://localhost:3000/quizz
```

#### Récupérer un quiz avec ses questions
```bash
GET http://localhost:3000/quizz/1?_embed=questions
```

#### Créer un quiz
```bash
POST http://localhost:3000/quizz
Content-Type: application/json

{
  "title": "Nouveau Quiz",
  "description": "Description du quiz"
}
```

### Questions

#### Récupérer toutes les questions
```bash
GET http://localhost:3000/questions
```

#### Récupérer les questions d'un quiz avec leurs réponses
```bash
GET http://localhost:3000/questions?quizzId=1&_embed=answers
```

#### Récupérer une question avec ses réponses
```bash
GET http://localhost:3000/questions/1?_embed=answers
```

#### Créer une question
```bash
POST http://localhost:3000/questions
Content-Type: application/json

{
  "quizzId": 1,
  "title": "Votre question ici ?"
}
```

### Réponses

#### Récupérer toutes les réponses
```bash
GET http://localhost:3000/answers
```

#### Récupérer les réponses d'une question
```bash
GET http://localhost:3000/answers?questionId=1
```

#### Créer une réponse
```bash
POST http://localhost:3000/answers
Content-Type: application/json

{
  "questionId": 1,
  "text": "Votre réponse",
  "isCorrect": false
}
```

### Mise à jour et suppression

#### Modifier (PUT ou PATCH)
```bash
PUT http://localhost:3000/questions/1
PATCH http://localhost:3000/questions/1
```

#### Supprimer
```bash
DELETE http://localhost:3000/questions/1
```

## Paramètres de requête utiles

### Relations
- `_embed` : Inclure les ressources enfants (ex: `?_embed=questions`)
- `_expand` : Inclure la ressource parente (ex: `?_expand=quizz`)

### Filtres
- Filtrer par propriété : `?quizzId=1`
- Recherche : `?q=mot-clé`

### Pagination
- `_page` et `_limit` : `?_page=1&_limit=10`

### Tri
- `_sort` et `_order` : `?_sort=title&_order=asc`

## Exemples d'utilisation avec curl

```bash
# Récupérer un quiz complet avec questions et réponses
curl "http://localhost:3000/quizz/1?_embed=questions"

# Récupérer les questions avec réponses
curl "http://localhost:3000/questions?quizzId=1&_embed=answers"

# Créer une nouvelle question
curl -X POST http://localhost:3000/questions \
  -H "Content-Type: application/json" \
  -d '{"quizzId": 1, "title": "Nouvelle question ?"}'
```

## Documentation complète

Pour plus d'informations sur json-server : https://github.com/typicode/json-server
