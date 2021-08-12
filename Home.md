# TweetSets (TS) data dictionary

When `store_tweet` is `True`, all fields present in the Tweet's JSON representation are available in the JSON extract. A subset of those fields are exposed in the CSV extract; an overlapping but slightly different set of fields are searchable in the Elasticsearch (ES) index. 

CSV fields are derived (with some exceptions, as noted below) from the [twarc.json2csv tool, v. 1.12.1](https://github.com/DocNow/twarc/blob/v1.12.1/twarc/json2csv.py). 

In the following definitions, elements are presumed to lie at the root of the Tweet schema if not prefixed by another element.

- `id` (CSV), `tweet_id` (ES): the `id_str` attribute.
- `tweet_url` (CSV): persistent URL to the Tweet, using the format `https://twitter.com/{user.screen_name}/status/{id_str}`
- `created_at` (CSV): the unparsed timestamp of the Tweet
- `created_at` (ES), `parsed_created_at` (CSV): the timestamp of the Tweet, parsed according to [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601#Time_zone_designators). The TS representation differs slightly from twarc's, though both are valid implementations:
   - twarc 1.12.1:  `2020-03-05 01:54:04+00:00`
   - TS 2.2: `2020-03-05T01:54:04Z` 
- `user_screen_name`: from `user.screen_name`
- `text`: Uses `extended_tweet.full_text` (or `retweeted_status.extended_tweet.full_text` for retweets) when present; otherwise, defaults to the `text` field. 
- `tweet_type`: one of `['reply', 'retweet', 'quote', 'original']`, depending on the presence of the `in_reply_to_status_id`, `retweeted_status`, or `quoted_status` fields, respectively.
- `coordinates` (CSV): from `coordinates.coordinates`.



- `text`
   - 2.1:  Field is truncated and, in the case of retweets, prefixed with `RT @screen_name` where `screen_name` is the screen name of the user's Tweet being retweeted. 
   - 2.2: Includes the full text of the Tweet but, in the case of retweets, omits the prefixed screen name (which is available in the `retweet_or_quote_screen_name` field). Omits newline characters. Includes the text from `quoted_status` as well as `retweeted_status`.
   - json2csv 1.12 (for reference): Includes newline characters; does not include text from `quoted_status`.
- `hashtags` 
   - 2.2: Includes hashtags from `retweeted_status` and `extended_entities` as well as `entities` fields.
   - 2.1: Only from `entities` field.
   - json2csv 1.12 (for reference): Includes `retweeted_status` but not `extended_entities` hashtags. 
- `media`
  - 2.2: Derives from `entities.media_url_https` or  `extended_entities.media_url_https`, per twarc.json2csv 1.12.
  - 2.1: Use the `expanded_url` field in `entities.media` or `extended_entities.media`.
- Boolean fields, including `user_default_profile_image` and `user_verified`, now use the lowercase version of the Boolean values.

- Following the logic in `models.py`:
   - The new implementation derives the `urls` field from the `extended_tweet.entities` element, when present, and if not, from the `entities` element at the root level. Current implementation does not retrieve URL's from the `extended_tweet` element. 
   - The `urls` field does **not** include Twitter URL's when the `tweet_type` is `quote`.
  

