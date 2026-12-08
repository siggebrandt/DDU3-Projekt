# QuizSite

![Deno](https://img.shields.io/badge/Deno-000000?style=for-the-badge&logo=deno&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=1f1f1f)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)

QuizSite är en webbaserad frågesportsapplikation som utvecklades inom kursen **Digital design och utveckling 3** vid Malmö universitet under vårterminen 2025. Användare kan skapa konton, välja kategori och svårighetsgrad, spela flervalsquiz och följa sina resultat på en topplista. Frågorna hämtas från Open Trivia DB, medan konton och resultat sparas lokalt i en JSON-fil.

## Funktioner

- Registrering, inloggning, profilbilder samt inställningar för lösenord och konto
- Frågesporter med tio flervalsfrågor på svårighetsgraderna lätt, medel eller svår
- Frågor hämtas från [Open Trivia DB](https://opentdb.com/)
- Användarnas resultat och topplista sparas lokalt i en JSON-fil
- Bilder för kategorier och profiler hämtas från Pexels

## Teknik

- **Körtid och server:** Deno
- **Gränssnitt:** HTML, CSS och JavaScript i webbläsaren
- **Datalagring:** `backend/database.json`
- **Externa tjänster:** Open Trivia DB för frågor och Pexels för bilder

## Kör lokalt

Deno krävs. Starta servern från projektets rotmapp:

```sh
deno run --allow-all backend/server.js
```

Öppna sedan [http://localhost:8000](http://localhost:8000).

Servern visar webbgränssnittet och tillhandahåller API:et på port `8000`. För att skapa frågesporter krävs internetanslutning till Open Trivia DB. Ändringar av konton och resultat sparas i `backend/database.json`.

## API-referens

API:et finns på `http://localhost:8000`. GET-anrop kräver ingen begärandekropp. POST-, PATCH- och DELETE-anrop ska ha en giltig JSON-kropp och `Content-Type: application/json`. Hanterarna svarar med `406` vid fel innehållstyp om kroppen först kan läsas som JSON. `OPTIONS` hanteras för CORS från alla origins och svarar med `204`. Hanterade API-svar är JSON.

| Metod    | Sökväg                     | Begärandekropp                                                | Funktion och svar                                                                                                                                                                                                                                                     |
| -------- | -------------------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET`    | `/users`                   | —                                                             | Hämtar alla användare. `200`: lista med användarobjekt.                                                                                                                                                                                                               |
| `GET`    | `/user/:id`                | —                                                             | Hämtar användare via numeriskt ID. `200`: användarobjekt; `404`: JSON-sträng om användaren saknas.                                                                                                                                                                    |
| `GET`    | `/quiz/all`                | —                                                             | Hämtar sparade frågesporter. `200`: lista med frågesportobjekt.                                                                                                                                                                                                       |
| `POST`   | `/register`                | `{ "username": "…", "password": "…", "email": "…" }`          | Skapar ett konto. `201`: skapat användarobjekt; `409`: användarnamnet finns redan. Saknade fält hanteras inte med ett uttryckligt svar.                                                                                                                               |
| `POST`   | `/login`                   | `{ "username": "…", "password": "…" }`                        | `200`: användarobjekt; `404`: användaren saknas; `401`: fel lösenord; `400`: uppgifter saknas.                                                                                                                                                                        |
| `POST`   | `/quiz/create`             | `{ "difficulty": "easy", "category": 9 }`                     | Hämtar och sparar tio frågor. Svårighetsgrad: `easy`, `medium` eller `hard`; kategori: Open Trivia DB-ID. `200`: frågesportobjekt; `400`: fält saknas eller Open Trivia DB misslyckas.                                                                                |
| `PATCH`  | `/settings/changePassword` | `{ "username": "…", "password": "…", "newPassword": "…" }`    | Ändrar lösenord. `200`: uppdaterat användarobjekt; `404`: användaren saknas; `401`: fel nuvarande lösenord; `400`: fält saknas eller lösenorden är lika.                                                                                                              |
| `PATCH`  | `/user/:id/score`          | `{ "difficulty": "easy", "correct": 8, "answered": 10 }`      | Uppdaterar resultat för nivån `easy`, `medium` eller `hard`. `200`: JSON-sträng; `404`: användaren saknas. Alla tre värden måste vara truthy; annars returneras inget uttryckligt svar, så exempelvis `correct: 0` uppdateras inte. En okänd nivå kan orsaka ett fel. |
| `PATCH`  | `/user/:id/profilePic`     | `{ "profilePic": "https://example.com/profilbild.jpg" }`      | Uppdaterar användarens profilbild. `200`: JSON-sträng; `400`: värdet saknas; `404`: användaren saknas.                                                                                                                                                                |
| `DELETE` | `/settings/deleteAccount`  | `{ "username": "…", "password": "…", "repeatPassword": "…" }` | Raderar kontot. `200`: JSON-sträng; `404`: användarnamnet saknas; `401`: fel lösenord; `400`: fält saknas eller lösenorden skiljer sig.                                                                                                                               |

Servern levererar också webbgränssnittet till webbläsaren: startsidan och tillhörande JavaScript-, CSS- och favicon-filer.

### Användarobjekt

| Fält                                          | Typ    | Innehåll                                  |
| --------------------------------------------- | ------ | ----------------------------------------- |
| `id`                                          | number | Användarens ID.                           |
| `username`, `password`, `email`, `profilePic` | string | Kontouppgifter och profilbild.            |
| `score`                                       | object | Resultat grupperade efter svårighetsgrad. |
| `score.easy`, `score.medium`, `score.hard`    | object | Resultatet för respektive nivå.           |
| `score.<nivå>.correct`                        | number | Antal rätta svar.                         |
| `score.<nivå>.answered`                       | number | Antal besvarade frågor.                   |

### Frågesportobjekt

| Fält         | Typ    | Innehåll                                                                  |
| ------------ | ------ | ------------------------------------------------------------------------- |
| `questions`  | array  | Frågeobjekt från Open Trivia DB; deras format definieras av den tjänsten. |
| `category`   | string | Kategorinamnet från den första frågan.                                    |
| `difficulty` | string | Vald svårighetsgrad.                                                      |
| `id`         | number | Sätts till `1` om databasen är tom, annars till högsta befintliga ID + 1. |
| `playedBy`   | array  | Skapas tom och fylls inte av den nuvarande koden.                         |

## Data och säkerhet

Projektet är avsett för lokal utveckling och kursarbete. Data sparas i `backend/database.json`; den nuvarande implementationen lagrar lösenord i klartext och kan inkludera dem i API-svar med användarobjekt.

## Projektstruktur

```text
DDU3-Projekt/
├── backend/                 # Deno-server och data
│   ├── routes/              # API-hanterare
│   │   ├── delete.js
│   │   ├── get.js
│   │   ├── patch.js
│   │   └── post.js
│   ├── database.json        # Lokal databas
│   └── server.js            # Serverns startfil
├── frontend/
│   ├── public/              # Webbgränssnittets HTML, CSS, JS och resurser
│   └── test/                # Frontendtester och testdata
├── README.md
└── .gitignore
```
