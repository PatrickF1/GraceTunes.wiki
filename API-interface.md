# V1 API
base path = /api/v1
## Songs
### View song
GET /songs/:id

Query params: only one of these can apply at a time
- key
- disable_chords
- numbers

### Create song
POST /songs

TODO: how to implement CSRF protection?

### Edit song
PUT /songs

### Search songs
GET path/songs

Query params
- q: query
- k: preferred key
- t: tempo
- s: sort, can be 'Newest First', 'Most Popular First', 'Relevance'

### Delete song
DELETE /songs/:id
Empty response

## Audits
### Song history
GET /songs/:id/history?action=
Return list of audit objects

### Global song history
GET /songs/history
Return list of audit objects
