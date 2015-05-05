Carte provides some simple JSON simple API and RSS feeds.

## Table of Contents

* [`GET /cards.json`](#get-cardsjson)
* [`GET /cards/:title.json`](#get-cards-titlejson)
* [`GET /cards/:title/history.json`](#get-cards-title-historyjson)
* [`POST /cards.json`](#post-cardsjson)
* [`PUT /cards/:title.json`](#post-cards-titlejson)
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

## `GET /cards/:title.json`

**Path Params**

| Name    | Type   | Description
|---------|--------|------------
| title   | String | Title to retrieve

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