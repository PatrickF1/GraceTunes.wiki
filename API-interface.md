# V1 API
base path = /api/v1

## Songs
### View song
GET /songs/:id

Query params: only one of these can apply at a time
- format: 'numbers', 'no_chords'
- key

### Create song
POST /songs

TODO: how to implement CSRF protection?

### Edit song
PUT /songs

### Search songs
GET path/songs

Query params: purposely abbreviated to save space on url limit
- q: user search query
- k: preferred key, no filtering by key if unspecified
- t: tempo, no filtering by tempo if unspecified
    - can be 's' for slow, 'm' for medium, 'f' for fast
- s: sort
    - can be 'd' for date, 'p' for popularity, or 'r' for relevance
    - defaults to relevance
- c: count of songs to return per page
    - defaults to 10
- p: page number, used for pagination
    - defaults to 1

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
