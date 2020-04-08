## GET /posts/search

*Note: Access to the Search is restricted to a limited set customers and usage requires prior approval by CrowdTangle.*

Retrieve a set of posts for the given parameters and search terms. This endpoint, unlike the main `/posts` endpoint, searches the entire, cross-platform CrowdTangle system of posts. It can be limited by lists and accounts, but by default will search beyond the dashboard the token is associated with.

#### Endpoint 

`GET https://api.crowdtangle.com/posts/search`

#### Parameters

Note: **Please use startDate!** Our system works much more quickly (and with much less strain) when it only has to search a subset of dates for your data. If you're looking only for posts in 2019, put in a startDate of 2019-01-01 and our system will know it can ignore years' worth of data. If the event you're interested in happened yesterday, put that in and it will return very quickly! We're not making startDate mandatory, but please strongly consider using it!

Parameter | Default | Options | Description 
----------|---------|---------|-------------
and | `null` | - | Post search is split into OR, AND and NOT chunks. This is the AND section. Each is a phrase match, meaning that `searchTerm` is "CrowdTangle, API" and `and` is "so fast, great documentation," it will search for (("CrowdTangle" AND "so fast" AND "great documentation") OR ("API" AND "so fast" AND "great documentation")).
count | `10` | `1-100` | The number of posts to return.
endDate | now | - | The latest date at which a post could be posted. Time zone is UTC. Format is “yyyy-mm-ddThh:mm:ss” or “yyyy-mm-dd” (defaults to time 00:00:00).
language | null (all languages)| 2-character Locale code | Exceptions: Some languages require more than two characters: Chinese (Simplified) is zh-CN and Chinese (Traditional) is zh-TW.
inAccountIds | null | - |A comma-separated list of the IDs of accounts to search within. 
inListIds | null | - | A comma-separated list of the IDs of lists to search within. 
minInteractions | `0` | `> 0` | If set, will exclude posts with total interactions below this threshold.
minSubscriberCount | `0` | `> 0` | The minimum number of subscribers an account must have to be included in the search results. 
not | `null` | - | A corollary to `and`, `not` will exclude all posts matching this word/phrase. 
notInAccountIds | null | - |A comma-separated list of the IDs of accounts to exclude. This behaves the same as notInListIds, except with specific accounts. 
notInListIds | null | - |  A comma-separated list of the the IDs of lists to exclude from results. For instance, if don't want to see news outlet mentions of your search term, 'Lebron James,' you could exclude your sports publishers list.
notInTitle | `null` | - | Exclude all posts whose _account_ title matches this term. E.g. search for "CrowdTangle" but ignore any accounts that include the word "CrowdTangle" to see what other accounts are posting.
offset | `0` | `> 0` | The number of posts to offset (generally used for pagination). Pagination links will also be provided in the response.
platforms | `null` (i.e., all platforms) | facebook, instagram, reddit | The platforms from which to retrieve posts. This value can be comma-separated.
searchTerm | `null` | Any string | Post search is split into OR, AND and NOT chunks. This is the OR section. Each is a phrase match, meaning that "CrowdTangle API, organized so cleanly" will search for "CrowdTangle API" or "organized so cleanly." If you want to find those phrases together, put one in here and put one in the AND section.
sortBy | `overperforming` | `date`, `interaction_rate`, `overperforming`, `total_interactions`, `underperforming` | The method by which to filter and order posts.
startDate | `null`| - | The earliest date at which a post could be posted. Time zone is UTC. Format is “yyyy-mm-ddThh:mm:ss” or “yyyy-mm-dd” (defaults to time 00:00:00). This must be before endDate. Timeframe and startDate are mutually exclusive; if both are passed, startDate will be preferred.
timeframe | `6 HOUR` | Any valid SQL interval (No, we don't pass it through to our database. Don't be silly) | The interval of time to consider from the endDate. Timeframe and startDate are mutually exclusive; if both are passed, startDate will be preferred.
types | `null` (all) | `episode`, `extra_clip`, `link`, `live_video`, `live_video_complete`, `live_video_scheduled`, `native_video`, `photo`, `status`, `trailer`, `video`, `vine`, `youtube` | The types of post to include. These can be separated by commas to include multiple types. If you want all live videos (whether currently or formerly live), be sure to include both live_video and live_video_complete.
verifiedOnly | `false` | - | Limit results to verified accounts only. Note, this only applies to platforms that supply information about verified accounts.

#### Response

The Response contains both a status code and a result. The status will always be 200 if there is no error. The result contains an array of [post objects](https://github.com/CrowdTangle/API/wiki/Post) and a [pagination object](https://github.com/CrowdTangle/API/wiki/Pagination) with URLs for both the next and previous page, if they exist. Below is an example response. 

<!-- https://api.crowdtangle.com/posts/2013897106?token=TOKEN -->
```
{
  "status": 200,
  "result": {
    "posts": [
      {
        "id": 2013897106,
        "platformId:" "8245623462_10153874455838463",
        "platform": "Facebook",
        "date": "2016-03-24 00:47:16",
        "updated": "2017-04-14 22:35:20",
        "type": "native_video",
        "message": "LeBron James with a monster first half of highlights for the Cleveland Cavaliers!",
        "expandedLinks": [
          {
            "original": "https://www.facebook.com/nba/videos/10153874455838463/",
            "expanded": "https://www.facebook.com/nba/videos/10153874455838463/"
          }
        ],
        "link": "https://www.facebook.com/nba/videos/10153874455838463/",
        "postUrl": "https://www.facebook.com/nba/posts/10153874455838463",
        "subscriberCount": 29215226,
        "score": 2.1423105540938283,
        "media": [
          {
            "type": "video",
            "url": "https://video.xx.fbcdn.net/hvideo-xpl1/v/t42.1790-2/12900635_575435455966516_2042072092_n.mp4?efg=eyJybHIiOjg1OCwicmxhIjo1ODMsInZlbmNvZGVfdGFnIjoic3ZlX3NkIn0%3D&rl=858&vabr=477&oh=9517d83ef9989d118408c1b40547a4c5&oe=56F5BE01",
            "height": 0,
            "width": 0
          },
          {
            "type": "photo",
            "url": "https://fb-s-b-a.akamaihd.net/h-ak-xft1/v/t15.0-10/s720x720/1067455_10153874459148463_1224669207_n.jpg?_nc_log=1&oh=5bc266c40ec589e72a57b24071e9a44b&oe=599922AE&__gda__=1501402904_1d6cde9fa2fd961836fb3d837c5e9f47",
            "height": 405,
            "width": 720,
            "full": "https://scontent.xx.fbcdn.net/hvthumb-xfp1/v/t15.0-10/s720x720/1067455_10153874459148463_1224669207_n.jpg?oh=9ee5128ce31229fde1a2afb313775581&oe=5796F9AE"
          }
        ],
        "statistics": {
          "actual": {
            "likeCount": 43511,
            "shareCount": 2913,
            "commentCount": 770,
            "loveCount": 542,
            "wowCount": 886,
            "hahaCount": 67,
            "sadCount": 5,
            "angryCount": 4
          },
          "expected": {
          "likeCount": 15442,
          "shareCount": 696,
          "commentCount": 261,
          "loveCount": 359,
          "wowCount": 296,
          "hahaCount": 35,
          "sadCount": 5,
          "angryCount": 5
          }
        },
        "account": {
          "id": 13509,
          "name": "NBA",
          "handle": "nba",
          "profileImage": "https://scontent.xx.fbcdn.net/v/t1.0-1/p50x50/14702298_10154466099813463_299662269705201551_n.jpg?oh=64e2c4cb2649e9596bf78faee8e1ff67&oe=59971989",
          "subscriberCount": 32956182,
          "url": "https://www.facebook.com/8245623462",
          "platform": "Facebook",
          "platformId": "8245623462",
          "verified": true
        }
      }
    ]
  }
}
```

