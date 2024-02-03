# Songs
## View song
GET /api/v1/songs/:id?key=
Return JSON object of song, whatever we're doing right now

## Create song
POST api/v1/songs

## Edit song
PUT api/v1/songs

## Search songs
GET /api/v1/songs

Params
- q: query
- k: preferred key
- t: tempo
- s: sort, can be 'Newest First', 'Most Popular First', 'Relevance'

## Delete song
DELETE api/v1/songs/:id
Empty response

# Audits
## Song history
GET /api/v1/songs/:id/history?action=
Return list of audit objects

## Global song history
GET /api/v1/songs/history
Return list of audit objects
