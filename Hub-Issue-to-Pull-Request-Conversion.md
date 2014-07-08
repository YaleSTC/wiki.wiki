### ~~THIS IS TECHNICALLY DEPRECATED, BUT SUPER USEFUL~~ Not recommended but left for posterity
~~If you have [hub](http://hub.github.com/), GitHub's set of command-line tools, installed on your machine, it's easy to convert an existing issue to a pull request instead of creating a new pull request on top of existing issues. The command to do so (assuming you have `hub` aliased as `git`) is:~~

~~`git pull-request -i ISSUE_NUMBER -b BASE_BRANCH [e.g. development] -h PULL_REQUEST_BRANCH`~~


~~The branches can either be specified as "branch", "owner:branch", or "owner/repo:branch".~~

~~**Source:** [`man hub`](http://hub.github.com/hub.1.html)~~

After discussions w/ @mnquintana and @dgoerger it's been established that while this conversion does keep the number of issues down, it isn't really good practice since issues and pull requests are fundamentally different. As such its use is not recommended.