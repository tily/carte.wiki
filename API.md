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
GET /api/cards.json?sort=title&order=asc&tags=people&title=%5EThe%20(C%7CE)
```

```
200 OK
{
  "cards": [
    {
      "content": "The Chariot (VII) is the seventh trump or Major Arcana card in most traditional Tarot decks. It is used in game playing as well as in divination.",
      "tags": [
        "tarot",
        "arcana",
        "people"
      ],
      "title": "The Chariot (VII)"
    },
    {
      "content": "The Emperor (IV) is the fourth trump or Major Arcana card in traditional Tarot decks. It is used in game playing as well as in divination.",
      "tags": [
        "tarot",
        "arcana",
        "people"
      ],
      "title": "The Emperor (IV)"
    },
    {
      "content": "The Empress (III) is the third trump or Major Arcana card in traditional Tarot decks. It is used in Tarot card games as well as divination.",
      "tags": [
        "tarot",
        "arcana",
        "people"
      ],
      "title": "The Empress (III)"
    }
  ],
  "pagination": {
    "current_page": 1,
    "total_pages": 1,
    "total_entries": 3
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