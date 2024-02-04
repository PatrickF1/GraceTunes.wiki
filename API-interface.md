# V1 API
base path = /api/v1

## Songs
### View song
GET /songs/:id

Query params: only one of these can apply at a time
- format: 'numbers', 'no_chords'
- key

Returns the song as a JSON object.

### Create song
POST /songs

Ideally, headers would include a CSRF token from the cookie to prevent request forgery. But we can skip this for now.

Returns the song as a JSON object.

### Edit song
PUT /songs

Returns the song post-modification as a JSON object.

### Search songs
GET /songs

Query params: purposely abbreviated to save space on url limit
- q: user search query
- k: preferred key, no filtering by key if unspecified
- t: tempo, no filtering by tempo if unspecified
    - can be 's' for slow, 'm' for medium, 'f' for fast
- s: sort
    - can be 'd' for date, 'p' for popularity, or 'r' for relevance
    - defaults to relevance
- p: page number, used for pagination
    - defaults to 1
- n: numbers of songs to return per page, AKA page size
    - defaults to 10

Returns a JSON object
- data: an array of the matching songs JSON objects
- total_count: number of songs
- filtered_count: number of songs after filtering

### Delete song
DELETE /songs/:id

Returns 204 no content on success

## Audits
### Song history
GET /audits/songs/:id

Return list of up to 100 of the most recent audits for the song

### Global song history
GET /audits/songs

Query params
- action: no filtering by action if unspecified
    - can be 'create', 'update', 'delete'
- page_num, defaults to 1 if unspecified
- page_size, defaults to 20 if unspecified

Return a list of audit objects
- data: an array of the matching songs JSON objects
- total_count: number of total audits
- filtered_count: number of audits after filtering