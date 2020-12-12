All the code relating to the Twitter API using tweepy is in source.py.

The documentation for tweepy can be found [here](http://docs.tweepy.org/en/latest/) 

### Getting Replies
[this](https://github.com/a-mere-peasant/Draw_This_/blob/8ff83e05a8944522871ccebb95b60441b47ba600/source.py#L23) is a workaround for getting replies via the API , taken from stackoverflow [here](https://stackoverflow.com/questions/52307443/how-to-get-the-replies-for-a-given-tweet-with-tweepy-and-python)

If you want to change the number of tweets whose replies to consider change the .items(`Insert number here`) on [this line](https://github.com/a-mere-peasant/Draw_This_/blob/8ff83e05a8944522871ccebb95b60441b47ba600/source.py#L25),default is 1, so it only gets your latest tweet.

Similarly if you want to change the number of replies being considered ,Well technically not the number of replies but the pool of tweets mentioning you with `@YOUR_HANDLE` in the tweet, change the .items(`Insert number here`) on [this line](https://github.com/a-mere-peasant/Draw_This_/blob/8ff83e05a8944522871ccebb95b60441b47ba600/source.py#L27)

Remove [this line](https://github.com/a-mere-peasant/Draw_This_/blob/8ff83e05a8944522871ccebb95b60441b47ba600/source.py#L28) and [this line](https://github.com/a-mere-peasant/Draw_This_/blob/8ff83e05a8944522871ccebb95b60441b47ba600/source.py#L29) if you want all the tweets with `@YOUR_HANDLE` in them, not just replies.You might want to remove the `tweet.favorite_count>0` condition if you want tweets which have no likes ( ❤️ ) , this is just used for voting purposes so tweets with 0 likes are not considered.

[this](https://github.com/a-mere-peasant/Draw_This_/blob/8ff83e05a8944522871ccebb95b60441b47ba600/source.py#L36) gets the words from the tweet, for our purposes we only consider tweets with a single word (excluding `@Draw_This_`), if you want to modify or delete this limit look [here](https://github.com/a-mere-peasant/Draw_This_/blob/8ff83e05a8944522871ccebb95b60441b47ba600/source.py#L43)