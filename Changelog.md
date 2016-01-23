##### Guide
* **(+)** - New feature
* **(C)** - Feature change
* **(F)** - Fix or minor improvements
* **(B)** - Backend improvement

# Releases

## v1.3.6 - Sat, 23rd January 2016
* **(+)** PM request support!

## v1.3.5 - Mon, 20th January 2016
* **(+)** **MOBI download support for AO3 and FFN/AO3/FP!**
* **(F)** Better AO3 result formatting.
* **(B)** Much more accurate download link finding for AO3!

## v1.4.0b - Sun, 10th January 2016
* **(+)** Adult FanFiction is now supported (*direct link support only*). (```linkaff(subdomain:ID)``` will also work).
* **(C)** To prevent abuse, people can only delete calls to the bot they made.
* **(F)** AO3 Author Notes formatting fixed.
* **(B)** A basic logging system has been added.
* **(B)** Scrapers for other search engines added.
* **(B)** Much of the code has been refactored.

## v1.3.0 - Mon, 7th September 2015
* **(+)** Use *```ffnbot!refresh```* to refresh bot replies (eg. if you've edited your comment).
* **(+)** You can now delete a bot comment with *```ffnbot!delete```*! 
* **(B)** Wait times in between replies have been reduced. Expect (slightly) faster bot replies.

## v1.1.2 - Fri, 24th July 2015
* **(+)** Fanfiction.net downloads are now direct downloads! (They were previously routed through FicSave, which was quite slow)

## v1.1.0 - Sun, 19th July 2015
* **(+)** Added ffnbot!parent [(see "Usage")](https://github.com/tusing/reddit-ffn-bot/wiki/Usage)
* **(F)** Made footer smaller.
* **(B)** Added Changelog
* **(B)** Lots of refactoring
* **(B)** Switched from parsing hottest submissions into newest entries of comments and submissions.

# Upcoming Features
* **(+)** ffnbot!disable will disable the bot for the whole submission. Only enabled in opening posts.
* **(C)** ffnbot!parent now deletes previous posts.
* **(C)** ffnbot!delete will only work on replies replying to your comments/submissions.
* **(F)** AO3 does not include the summary any more. Thanks [jimbo64464](https://github.com/jimbo644664)
* **(B)** We now use multiple search engines. We expect that the amount of requests to google will now be sufficiently less to avoid being banned. Currently implemented are Google, Bing, Yahoo and DuckDuckGo.
* **(B)** We now don't wait between successful requests.
* **(B)** Moved querying of new submissions and comments into another thread. Less comments will be missed.
* **(B)** All comments are checked now.
* **(B)** And lots of refactoring
* **(B)** We now use config files.
* **(B)** We now use the OAuth API.
* **(B)** We now support groups of stories. Actual implementations may follow.
* **(B)** We implemented our own google scraper as the old one broke in Python 3.5