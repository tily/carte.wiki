## Common Errors

## APIs

### Search Cards

```
GET /cards.json
```

#### Params

* title
  * regexp
* description
  * regexp
* order
  * desc
  * asc
* sort
  * title
  * created_at
  * updated_at
* page

#### response

#### sample 

## get card

GET /cards/:title.json

## get card history

GET /cards/:title/history.json

### Create Card

```
POST /cards.json
```

#### Body

* title
* name

### Update Card

```
PUT /cards/:title.json
```

#### JSON Fields

| Name      | Type            | Description 
|-----------|-----------------|-------------
| new_title | String          | new title to update
| content   | String          | markdown text to update
| tags      | Array of String | tags to update (not merged but overidden with the existing ones)

### Feeds

