Carte server provides JSON APIs and RSS Feeds.

For understanding, see also [API tests](https://github.com/tily/carte/blob/master/spec/server_spec.rb).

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

```
GET /api/cards/The%20Hierophant%20(V).json?context=title

```

```
200 OK
{
  "card": {
    "content": "The Hierophant (V), in some decks named The Pope, is the fifth trump or Major Arcana card in most traditional Tarot decks. It is used in game playing as well as in divination.",
    "tags": [
      "tarot",
      "arcana",
      "people"
    ],
    "title": "The Hierophant (V)",
    "version": 2,
    "lefts": [
      {
        "content": "The Fool or The Jester is one of the 78 cards in a Tarot deck; one of the 22 Trump cards that make up the Major Arcana. The Fool is unnumbered; sometimes represented as 0 (the first) or XXI (the second to last) or XXII (the last) Major Arcana in decks. It is used in divination as well as in game playing.",
        "tags": [
          "tarot",
          "arcana",
          "people"
        ],
        "title": "The Fool ()"
      },
      {
        "content": "The Magician, The Magus, or The Juggler (I) is the first trump or Major Arcana card in most traditional Tarot decks. It is used in game playing as well as in divination. In divination it is considered by some to succeed The Fool card, often numbered 0.",
        "tags": [
          "tarot",
          "arcana",
          "people"
        ],
        "title": "The Magician (I)"
      },
      {
        "content": "The High Priestess (II) is the second trump or Major Arcana card in most traditional Tarot decks. This card is used in game playing as well as in divination. In the first Tarot pack with inscriptions, the 18th-century woodcut Marseilles Tarot, this figure is crowned with the Papal tiara and labelled La Papesse, the Popess, a possible reference to the legend of Pope Joan.",
        "tags": [
          "tarot",
          "arcana",
          "people"
        ],
        "title": "The High Priestess (II)"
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
    "rights": [
      {
        "content": "The Star (XVII) is the seventeenth trump or Major Arcana card in most traditional Tarot decks. It is used in game playing as well as in divination.",
        "tags": [
          "tarot",
          "arcana"
        ],
        "title": "The Star"
      },
      {
        "content": "The Moon (XVIII) is the eighteenth trump or Major Arcana card in most traditional Tarot decks. It is used in game playing as well as in divination.",
        "tags": [
          "tarot",
          "arcana"
        ],
        "title": "The Moon"
      },
      {
        "content": "The Sun (XIX) is a trump card in the tarot deck. Tarot trumps are often called Major Arcana by tarot card readers.",
        "tags": [
          "tarot",
          "arcana"
        ],
        "title": "The Sun"
      },
      {
        "content": "Judgement (XX), or in some decks spelled Judgment, is a Tarot card, part of the Major Arcana suit usually comprising 22 cards.",
        "tags": [
          "tarot",
          "arcana"
        ],
        "title": "Judgement"
      }
    ]
  }
}
```

## `GET /cards/:title/history.json`

**Path Params**

| Name    | Type   | Description
|---------|--------|------------
| title   | String | Title to retrieve

**Example**

```
GET /api/cards/The%20Hierophant%20(V)/history.json
```

```
{
  "history": [
    {
      "content": "The Hierophant (V), in some decks named The Pope, is the fifth trump or Major Arcana card in most traditional Tarot decks. It is used in game playing as well as in divination.",
      "tags": [
        "tarot",
        "arcana"
      ],
      "title": "The Hierophant",
      "version": 2
    }
  ]
}
```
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

```
PUT /api/cards/The%20Hermit.json
{
  "new_title": "The Hermit (IX)",
  "tags": [
    "tarot",
    "arcana",
    "people"
  ]
}
```

```
201 Created
{}
```

## `GET /tags.json`

**Example**

```
GET /tags.json
```

```
{
  "tags": [
    {
      "name": "arcana",
      "count": 22
    },
    {
      "name": "people",
      "count": 10
    },
    {
      "name": "tarot",
      "count": 22
    }
  ]
}
```

## `GET /cards.xml` (RSS Feeds)

**Query Params**

(the same as [`GET /cards.json`](#get-cardsjson))

**Example**

* http://carte-sandbox.herokuapp.com/api/cards.xml?sort=updated_at&order=desc