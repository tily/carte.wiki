## Table of Contents

* [`GET /cards.json`](#get-cardsjson)
* [`GET /cards/:title.json`](#get-cards-titlejson)
* [`GET /cards/:title/history.json`](#get-cards-title-historyjson)

## `GET /cards.json`


**Request Params**

| Name    | Type   | Description
|---------|--------|------------
| title   | String | regexp to match card titles
| content | String | regexp to match card contents
| order   | String | sort order (desc, asc)
| sort    | String | sort key (title, created_at, updated_at)
| page    | String | page number to retrieve

#### Response JSON

#### sample 

## get card

GET /cards/:title.json

## get card history

GET /cards/:title/history.json

### Create Card

```
POST /cards.json
```

#### Request JSON

| Name      | Type            | Description 
|-----------|-----------------|-------------
| title     | String          | new title to create
| content   | String          | content to create
| tags      | Array of String | tags to create

### Update Card

```
PUT /cards/:title.json
```

#### Request JSON

| Name      | Type            | Description 
|-----------|-----------------|-------------
| new_title | String          | new title to update
| content   | String          | content to update
| tags      | Array of String | tags to update (not merged but overidden with the existing ones)

#### Response JSON

### List Tags

### Feeds

