##### Guide
* **(+)** - New feature
* **(C)** - Feature change
* **(F)** - Fix or minor improvements
* **(B)** - Backend improvement

# Releases

## v2.0.0 - Mon, 2nd April 2014

Noticeable front-end (user-facing) improvements:
* **(F)** Replies are finally **in order**! The bot will reply in the same order that you list your stories! This was one of the most commonly requested features and the most frustrating aspect of the bot as reported by many users.
* **(C)** The story limit per user has been lifted from 30 fics per day to 60.
* **(F)** `linksub` actually works now. Use this feature to recommend *all fics from a thread* (with v2.0.0+ bot comments). Take a look: **linksub(https://www.reddit.com/r/HPfanfiction/comments/88rq4j/unique_well_done_fics/)**. You can recommend multiple threads like this, separated by semicolons. You can also use hyperlinks or just the sub ID `88rq4j` in the parentheses when using this, instead of the full URL.
* **(F)** Context markers like ffnbot\!slim, ffnbot\!refresh also work better now.
* **(+)** Replies will be much faster!
* **(F)** Links should look better on the official iOS app. Still not perfect because the official app has many issues. I'd recommend you switch to [Apollo](https://itunes.apple.com/app/id979274575) if you're using Reddit on iOS!

Back-end improvements:
* **(B)** Refactor: Code is *much* cleaner.
* **(B)** Less state: Bot does not need to know which comments it has replied to anymore. (Before this update, the bot was keeping track of 387,804 comments and submissions. Now it keeps track of 1.)
* **(B)** Streams: Comments on the subreddit are immediately pushed to the bot now.
* **(B)** OAuth: More secure and less rate limiting by Reddit.
* **(B)** PRAW 5.4.0: Not using an outdated API anymore.
* **(B)** Config file support: You don't need to edit the bot's python scripts to customize it.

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