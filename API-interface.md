# V1 API
## Songs
### View song
GET /api/v1/songs/:id

Query params: only one of these can apply at a time
- key
- disable_chords
- numbers

### Create song
POST api/v1/songs

### Edit song
PUT api/v1/songs

### Search songs
GET /api/v1/songs

Query params
- q: query
- k: preferred key
- t: tempo
- s: sort, can be 'Newest First', 'Most Popular First', 'Relevance'

### Delete song
DELETE api/v1/songs/:id
Empty response

## Audits
### Song history
GET /api/v1/songs/:id/history?action=
Return list of audit objects

### Global song history
GET /api/v1/songs/history
Return list of audit objects
