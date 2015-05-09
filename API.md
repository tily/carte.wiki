Carte server provides JSON APIs and RSS Feeds.

### Table of Contents

* [`GET /cards.json`](#get-cardsjson)
* [`GET /cards/:title.json`](#get-cards-titlejson)
* [`GET /cards/:title/history.json`](#get-cards-title-historyjson)
* [`POST /cards.json`](#post-cardsjson)
* [`PUT /cards/:title.json`](#put-cards-titlejson)
* [`GET /tags.json`](#get-tagsjson)
* [`GET /cards.xml`(RSS Feeds)](#get-cardsxml-rss-feeds)

## `GET /cards.json`

**Query Params**

| Name    | Type   | Description
|---------|--------|------------
| title   | String | Regexp to match card titles
| content | String | Regexp to match card contents
| tags    | String | Tag list to match cards (separated with comma)
| order   | String | Sort order (desc, asc)
| sort    | String | Sort key (title, created_at, updated_at)
| page    | String | Page number to retrieve

**Example**

```
GET /cards.json?sort=name&order=asc&title=aime
```

```
{
  "cards": [
    {
      "id": 28351,
      "title": "vraiment\r",
      "content": "本当に\r",
      "version": 1,
      "tags": [

      ]
    },
    {
      "id": 1113,
      "title": "aimer",
      "content": "[love, like]愛する,好む,...したい【用例】Les Anglais aiment les chiens. / J'aimerais vous revoir bientôt.",
      "version": 1,
      "tags": [

      ]
    },
    {
      "id": 1114,
      "title": "aimer bien",
      "content": "いい人だと思う【用例】Je l'aime bien. Je l'aime beaucoup même. — Ah bon !  Alors tu l'aimes tout court ? — Mais non ! c'est juste un copain.",
      "version": 1,
      "tags": [

      ]
    },
    {
      "id": 10631,
      "title": "essaimer",
      "content": "支店を出す",
      "version": 1,
      "tags": [

      ]
    }
  ],
  "page": {
    "current": 1,
    "total": 1
  }
}
```

## `GET /cards/:title.json`

**Path Params**

| Name    | Type   | Description
|---------|--------|------------
| title   | String | Title to retrieve

**Query Params**

| Name    | Type   | Description
|---------|--------|------------
| context | String | Context to populate lefts and rights (title, created_at, updated_at)

**Example**

## `GET /cards/:title/history.json`

**Path Params**

| Name    | Type   | Description
|---------|--------|------------
| title   | String | Title to retrieve

**Example**

## `POST /cards.json`

**JSON Params**

| Name      | Type            | Description 
|-----------|-----------------|-------------
| title     | String          | new title to create
| content   | String          | content to create
| tags      | Array of String | tags to create

**Example**

```
POST /cards.json
{
  "title": "The Magician",
  "content": "The Magician, The Magus, or The Juggler (I) is the first trump or Major Arcana card in most traditional Tarot decks. It is used in game playing as well as in divination. In divination it is considered by some to succeed The Fool card, often numbered 0.",
  "tags": [
    "tarot",
    "arcana"
  ]
}
```

```
201 Created
{}
```

## `PUT /cards/:title.json`

**Path Params**

| Name    | Type   | Description
|---------|--------|------------
| title   | String | Title to retrieve

**JSON Params**

| Name      | Type            | Description 
|-----------|-----------------|-------------
| new_title | String          | new title to update
| content   | String          | content to update
| tags      | Array of String | tags to update (not merged but overidden with the existing ones)

**Example**

## `GET /tags.json`

**Example**

```
GET /tags.json

{
  "tags": [
    {
      "count": 5,
      "name": "book"
    },
    {
      "count": 12,
      "name": "earth"
    },
    {
      "count": 1,
      "name": "fashion"
    }
  ]
}
```

## `GET /cards.xml` (RSS Feeds)

**Query Params**

(the same as [`GET /cards.json`](#get-cardsjson))

**Example**

* http://carte-sandbox.herokuapp.com/api/cards.xml?sort=updated_at&order=desc