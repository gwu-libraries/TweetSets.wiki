## 2.2

- `text`: Includes the full text of the tweet from the `extended_tweet` field (if present). For retweets, uses the text of the original tweet, but for quoted tweets, no longer appends the text of the quoted tweet.
- `hashtags`: Now includes the hashtags from the `extended_tweet` field, and for retweets, uses the hashtags from the original tweet.
- `urls`: Uses only the `expanded_url` element (not the shortened `url` element) but includes URL's from both `extended_tweet.entities` and `entities` fields. Does not omit Twitter URL's.
- Boolean fields now use the lowercase version of the Boolean values.
- CSV fields (unless otherwise specified in the data dictionary) follow the definitions in twarc.json2csv 1.12.1. 
  

