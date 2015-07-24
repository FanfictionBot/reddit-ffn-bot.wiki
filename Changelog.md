##### Guide: **(U)** = usage/aesthetic improvement; **(B)** = backend improvement

# Releases
## v1.1.2 - Fri, 24th July 2015
* **(U)** Fanfiction downloads are now direct downloads! (They were previously routed through FicSave for FFNet)


## v1.1.1 - Mon, 20th July 2015
* **(U)** Updated footer as requested in #77
* **(B)** Added a versioning system

## v1.1.0 - Sun, 19th July 2015
* **(U)** Made footer smaller.
* **(U)** Added ffnbot!parent [(see "Usage")](https://github.com/tusing/reddit-ffn-bot/wiki/Usage)
* **(B)** Added Changelog
* **(B)** Lots of refactoring
* **(B)** Switched from parsing hottest submissions into newest entries of comments and submissions.

# Upcoming Features
* **(B)** We now use multiple search engines. We expect that the amount of requests to google will now be sufficiently less to avoid being banned. Currently implemented are Google, Bing, Yahoo and DuckDuckGo.
* **(B)** We now don't wait between successful requests.
* **(B)** Moved querying of new submissions and comments into another thread. Less comments will be missed.
* **(B)** All comments are checked now.
* **(B)** And lots of refactoring