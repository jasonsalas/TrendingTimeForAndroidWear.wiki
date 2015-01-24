### Caching & scaling
The key cog that makes Trending Time work is the custom proxy handler that I wrote in Python, hosted on [Google App Engine](https://cloud.google.com/appengine/docs). Maybe at some point this will be a RESTful API using [Cloud Endpoints](https://cloud.google.com/appengine/docs/java/endpoints/), but it works wonderfully for now - high performance and beautiful scalability.

It uses [memcache](http://memcached.org/) to store data that's fetched from [Twitter's _/trends/place_ API](https://dev.twitter.com/rest/reference/get/trends/place), using the [Temboo Library for Twitter](https://www.temboo.com/library/Library/Twitter/). This is a pattern I've advocated for [for a long time](https://msdn.microsoft.com/en-us/library/aa479301.aspx). Because I've only got a finite number of monthly calls to Temboo with their freemium plan, minimizing the number of requests users make as more people download/install Trending Time is critical. This could very easily get out of hand and max-out my quota, leading to negative ratings [in Google Play](https://play.google.com/store/apps/details?id=wearables.jasonsalas.com.trendingtime) and unhappy users. So, my proxy sits between Temboo and the user. The memcache'd entry expires every 57 minutes, at which point [the next request rehydrates the cache](https://cloud.google.com/appengine/docs/python/memcache/usingmemcache) with fresh data from Twitter. 

In Trending Time's mobile module, [a configuration activity](https://github.com/jasonsalas/TrendingTime/blob/master/mobile/src/main/java/wearables/jasonsalas/com/trendingtime/ConfigurationActivity.java) enables/disables an AlarmManager that once an hour calls the proxy's URL. This meams for people running the app constantly, it'll only ever make 24 API calls day. Since the payload returned from he proxy is ~100 bytes, and with App Engine allotting 1 GB of daily bandwidth, Trending Time could reasonably facilitate about 419,000 installations per day before reaching capacity for API calls.

***

### Code
`import webapp2
import json

from temboo.Library.Twitter.Trends import Place
from temboo.core.session import TembooSession

from google.appengine.api import memcache

class TwitterTrendsProxyHandler(webapp2.RequestHandler):
	''' return the latest Twitter trends from the cache, or grabs a new set when the cache entry has expired '''
	def get(self):
		if memcache.get('cached_trends') is None:
			# caches the trending topics from the Twitter API for 57 minutes 
			# (the smart watch client periodically calls this proxy endpoint every 60th minute)
			memcache.add(key='cached_trends', value=self.get_twitter_trending_topics(), time=3420)
		
		self.response.out.write(memcache.get('cached_trends'))
	
	''' call the Temboo API to get a new batch of trending topics from Twitter for the "USA" region '''
	def get_twitter_trending_topics(self):
		# Create a session with your Temboo account details
		session = TembooSession(<TEMBOO_USER_ID>, <TEMBOO_APP_NAME>, <TEMBOO_APP_KEY>)

		# Instantiate the Choreo
		placeChoreo = Place(session)

		# Get an InputSet object for the Choreo
		placeInputs = placeChoreo.new_input_set()

		# Set the Choreo inputs
		placeInputs.set_AccessToken(<ACCESS_TOKEN>)
		placeInputs.set_ID(<ID>)
		placeInputs.set_AccessTokenSecret(<ACCESS_TOKEN_SECRET>)
		placeInputs.set_ConsumerSecret(<CONSUMER_SECRET>)
		placeInputs.set_ConsumerKey(<CONSUMER_KEY>)

		# Execute the Choreo
		TWITTER_JSON = placeChoreo.execute_with_results(placeInputs)

		# manipulate the trending topics by creating a single string (only the first 5 results are returned)
		data = json.loads(TWITTER_JSON.get_Response())
		response_trends = ''
		for trend in data[0]['trends'][:5]:
			response_trends += (trend['name'] + ';')
			
		return response_trends
		
application = webapp2.WSGIApplication([
	('/', TwitterTrendsProxyHandler),
], debug=False)`