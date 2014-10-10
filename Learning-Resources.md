## Resources for Programmers

### Quick Reference

- [DocHub.io](http://dochub.io/) - docs of functions and methods for CSS, JavaScript, jQuery, DOM, HTML, PHP, and Python. 

### APIs

- [Codecademy APIs course](http://www.codecademy.com/tracks/apis) 

### Command line / Terminal

- [Learn the Command Line the Hard Way](http://cli.learncodethehardway.org/book/) - a somewhat long, but complete (exercise-heavy) guide to using the command line. If you’re not already comfortable with the command line, you should do this. If you’re comfortable with the command line, you should still probably do this. 
- Customizing 
    - OS X’s Terminal application has a lot of configurable settings under Preferences. 
    - [Dotfiles](https://github.com/YaleSTC/wiki/wiki/Dotfiles) can help make your command prompt beautiful. 

### Databases

- [Learn SQL The Hard Way](http://sql.learncodethehardway.org/book/) 
- [Postgres, the Best Tool You’re Already Using](http://adamsanderson.github.io/railsconf_2013/?full#1) 
- [Visual Explanation of SQL Joins](http://www.codinghorror.com/blog/2007/10/a-visual-explanation-of-sql-joins.html) 

#### Supplementary

- [Use the Index, Luke! (SQL Tuning and Indexing)](http://use-the-index-luke.com/) - An in-depth guide to how indexes work in SQL DBs, more of an advanced topic, but it’s really interesting. 

### Git

#### Learning Git
1. [Try Git](http://www.codeschool.com/courses/try-git) - A great interactive intro to git. Start here. `15 min`
1. ["Git Immersion" Tutorial](http://gitimmersion.com/) - A great next step to take what you learned in ‘Try Git’ and apply it to your own computer. `~5-7h`
1. [Explain Git Concepts with D3](http://onlywei.github.io/explain-git-with-d3/#) - A visual guide. Type a command in their virtual terminal and see how things move. Shows you what's going on when you do each command. `30 min`
1. ["Learn Git Branching" Visual Tutorial](http://pcottle.github.io/learnGitBranching/) - A very visual guide, like the one above. Type a command in their virtual terminal to solve each "level". Levels are sort of like puzzles - each one reinforces an important git concept. Recommend doing items in both the "Main" tab and the "Remote" tab. `3-6h`
1. [A Successful Git Branching Model](http://nvie.com/posts/a-successful-git-branching-model/) - how many teams use git/github/branches to coordinate their efforts. `15 min`
1. Play with friends on git. Form a group of 2-4 people, create a github repo, add your friends as members. Each of you clone the repo. Play with it on your own, even with just text files. `Commit` some changes, `add` new files, modify some, delete some, make a couple of `branches` and put changes on those. Both of you should try to `push` your changes to github - the second person to push should run into obstacles! Fix them :). Intentionally make a difficult-to-merge change so you get a `merge conflict`, and fix that. Do this all together, next to each other, and help each other out. Have fun! `1-2h`

#### Videos
- [GitHub Music Video](http://www.youtube.com/watch?v=qT90jZP58jM)
- [GIT SCM Videos](http://git-scm.com/videos) - `4 videos, ~5min each` - "What is Version Control?", "What is Git?", "Get Going with Git", "Quick Wins with Git"
- [Git for Ages 4 and Up](http://www.youtube.com/watch?v=1ffBJ4sVUb4) - `1h 40m video` Recorded at a conference, slow presentation pace, good to have on in the background sometime. He really breaks down the concepts into manageable parts.

#### Reference Tools
While you're trying to use git, refer to these
- [Pro Git](http://git-scm.com/book) - the reference book for git. Want to know what "git revert" (or any command) really does? Check it out here!
- [Git Visual Cheatsheet](http://ndpsoftware.com/git-cheatsheet.html) - great for reference while you’re coding (“what’s that command again?”) 
- Oops! Something went wrong [So You Have A Mess On Your Hands](http://justinhileman.info/article/git-pretty/) - flowchart that helps you decide how to fix the situation.
- [Git The Simple Guide](http://rogerdudler.github.io/git-guide/index.html) - Nice pretty overview, some nice images.


#### Advanced Reading
- [Git from the Bottom Up](http://ftp.newartisans.com/pub/git.from.bottom.up.pdf) - If you've used git some already and you want to know how it /really/ works, this pdf is for you.
- [Build Git in Javascript](http://kushagragour.in/blog/2014/01/build-git-learn-git/) - Make your own (simplified) git using javascript. A great walkthrough if you sorta know git and sorta know javascript, helps you learn them both much better.

#### Create and sync a local branch with Github

The following commands create both a remote and local branch with tracking between them and check out the local branch. Make sure your base branch is up-to-date!

git push origin [BASE_BRANCH]:refs/heads/[NEW_BRANCH_NAME] git fetch origin git branch --track [NEW_BRANCH_NAME] origin/[NEW_BRANCH_NAME] git checkout [NEW_BRANCH_NAME]

For example: git push origin development:refs/heads/404_branch_not_found git fetch origin git branch --track 404_branch_not_found origin/404_branch_not_found git checkout 404_branch_not_found

### HTML & CSS

- [A Practical Guide to HTML & CSS](http://learn.shayhowe.com/) - A fantastic and relatively complete introduction to HTML & CSS 
- [W3Schools HTML Tutorials](http://www.w3schools.com/html/default.asp) and [CSS Tutorials](http://www.w3schools.com/css/default.asp) - The canonical and definitive resource for HTML/CSS. Not the clearest source, but still valuable. 

#### Supplementary

- [How Browsers Work](http://www.html5rocks.com/en/tutorials/internals/howbrowserswork/) 
- [CSS Layout Overview - LearnLayout.com](http://learnlayout.com/) 
- [CSS Positioning 101](http://alistapart.com/article/css-positioning-101) 
- [CSS Floats 101](http://alistapart.com/article/css-floats-101) 
- [CSS Overflow](http://css-tricks.com/the-css-overflow-property/) 
- [CSS Floats](http://css-tricks.com/all-about-floats/) 
- [Learn CSS Positioning in Ten Steps: position static relative absolute float](http://www.barelyfitz.com/screencast/html-training/css/positioning/) - a bit outdated, but still interesting 
- [Centering in CSS](http://www.w3.org/Style/Examples/007/center.en.html) 
- [Span vs Div & Inline vs Block](http://dustwell.com/div-span-inline-block.html) 
- [Child Selectors](http://www.w3.org/TR/CSS2/selector.html#child-selectors) vs [Descendant Selectors](http://www.w3.org/TR/CSS2/selector.html#descendant-selectors) 
- [TutsPlus 30 CSS Selectors You Must Memorize](http://code.tutsplus.com/tutorials/the-30-css-selectors-you-must-memorize--net-16048) 

### JavaScript

#### Books

- [JS the good parts](http://www.amazon.com/dp/0596517742/?tag=stackoverfl08-20) 
- [Eloquent JavaScript - Intro to JS](http://eloquentjavascript.net/contents.html) 

#### Interactive

- [CodeSchool](http://www.codecademy.com/tracks/javascript) 
- [Codecademy](http://www.codecademy.com/tracks/javascript) 

#### Reference

- [Mozilla Reference - Lots of good links](https://developer.mozilla.org/en/docs/JavaScript) 
- [Reintroduction to JS](https://developer.mozilla.org/en-US/docs/JavaScript/A_re-introduction_to_JavaScript?redirectlocale=en-US&redirectslug=A_re-introduction_to_JavaScript) 
- [Superhero JS - Advanced JS Articles](http://superherojs.com/) 

#### Videos

- [Crockford on JS - Video Lecture Series](http://yuiblog.com/crockford/) 

### Rails

- [Model View Controller (Lynda)](http://www.youtube.com/watch?v=3mQjtk2YDkM) 
- [Agile Web Development with Rails, 4th Ed](http://www.amazon.com/Agile-Web-Development-Rails-Programmers/dp/097669400X) 
    - available in the Developers Program Library 

- [RailsCasts](http://railscasts.com/) 
- [Getting Started with Rails](http://guides.rubyonrails.org/getting_started.html) 
- [Rails for Zombies](http://www.codeschool.com/courses/rails-for-zombies-redux) (also see part 2) 

#### Directory structure

- [Rails Anatomy](https://www.codeschool.com/code_tv/rails-anatomy) 
- [What code goes in the lib/ directory?](http://blog.codeclimate.com/blog/2012/02/07/what-code-goes-in-the-lib-directory/) 

#### Debugging

- [A Comprehensive Guide to Debugging Rails](http://www.jackkinsella.ie/2014/06/06/a-comprehensive-guide-to-debugging-rails.html) 

#### Testing

- [Learn TDD Without Getting Overwhelmed](http://www.justinweiss.com/blog/2014/06/02/how-to-learn-tdd-without-getting-overwhelmed/) 
- [Team Treehouse’s Intro to RSpec](http://blog.teamtreehouse.com/an-introduction-to-rspec) 
- [The RSpec Book](https://yalestc.github.io/pragprog.com/book/achbd/the-rspec-book%E2%80%8E) 
    - available in the Developers Program Library 

- [TutsPlus RSpec](http://code.tutsplus.com/tutorials/ruby-for-newbies-testing-with-rspec--net-21297) 
- [TestFirst](https://yalestc.github.io/testfirst.org/learn_ruby) 

#### Advanced

- [Sync - Realtime Rails Partials - chrismccord](http://chrismccord.com/blog/2013/04/21/sync-realtime-rails-partials/) 
- [DevMynd - Effective Rails - Part 2 - Hiding ActiveRecord](http://www.devmynd.com/blog/2013-3-effective-rails-part-2-hiding-activerecord?utm_source=rubyweekly&utm_medium=email) 

### Ruby

#### Core Content

- [Learn to Program (Chris Pine)](http://pine.fm/LearnToProgram/) - Great into to programming in general, that uses the Ruby Language. Suitable for beginners, intermediates may get something out of it as well. It’s very thorough and clear, building from the bottom up. 
    - available in the Developers Program Library. 

- [Why’s Poignant Guide](http://mislav.uniqpath.com/poignant-guide/book/) - Quirky Intro to Ruby (Comic?) 
    - Some ruby has changed, like hash notation 

- [Matz’ Ruby User’s Guide](http://www.rubyist.net/~slagell/ruby/) - lots of examples to illustrate points, good table of contents 
- [Humble Little Ruby Book](http://www.humblelittlerubybook.com/) 

#### Interactive, Hands-On

- [Try Ruby](https://yalestc.github.io/tryruby.com) - a quick whirlwind introduction to things that exist in Ruby. Hard to learn Ruby from this but it’s good to quickly see what Ruby exists. 
- [Ruby Monk](http://www.rubymonk.com/) - a full intro to ruby book with interactive examples. Not as good of a starting point as Chris Pine’s LearnToProgram, but a wonderful second resource. 
- [Ruby Koans](http://rubykoans.com/) - a thorough test-driven walkthrough of most of Ruby’s features. You’d learn soo much about Ruby after doing this, but it’s only useful after having programmed using Ruby already. 

#### For Purchase

- [Programming Ruby (The Pickaxe Book)](http://pragprog.com/book/ruby4/programming-ruby-1-9-2-0) 
    - available in the Developers Program Library 

- [Eloquent Ruby](http://www.amazon.com/Eloquent-Ruby-Addison-Wesley-Professional-Series/dp/0321584104) 
- [CodeAcademy - Ruby](http://www.codecademy.com/tracks/ruby) 

#### Iterators

- [Loops & Iterators](http://www.skorks.com/2009/09/a-wealth-of-ruby-loops-and-iterators/) 
- [Select, Reject, Collect, Inject, Detect](http://matthewcarriere.com/2008/06/23/using-select-reject-collect-inject-and-detect/) 

#### Exceptions & Error Handling

- [Ruby Exceptions - RubyLearning](http://rubylearning.com/satishtalim/ruby_exceptions.html) 
- [Ruby Exceptions - Bastard’s Book](http://ruby.bastardsbook.com/chapters/exception-handling/) 

#### Cheat Sheets

- [ZenSpider’s Cheat Sheet](http://www.zenspider.com/Languages/Ruby/QuickRef.html) 
- [Learn Ruby in Y Minutes](http://learnxinyminutes.com/docs/ruby/) 

#### Refactoring

- [SourceMaking’s Refactoring Guide](http://sourcemaking.com/refactoring/) 

#### Other

- [Understanding Ruby Symbols](http://glu.ttono.us/articles/2005/08/19/understanding-ruby-symbols) 
- [Refactoring: Ruby Edition](http://orbis.library.yale.edu/vwebv/holdingsInfo?searchId=2529&recCount=50&recPointer=0&bibId=9140606) by Martin Fowler 
- [Practical Object-Oriented Design in Ruby](http://orbis.library.yale.edu/vwebv/search?searchArg=practical+object+oriented+design+in+ruby&searchCode=GKEY%5E*&limitTo=none&recCount=50&searchType=1&page.search.search.button=Search)by Sandi Metz 

### Sinatra

- [Sinatra Restafari Book](http://sinatra.restafari.org/book.html) 
- [Rails Sinatra Comparison PDF](http://www.christopher-wood.com/papers/RailsSinatraComparison.pdf) 

### Web app basics (Ruby)

- [How The Web Works Overview](http://mkcohen.com/how-the-web-works-in-one-easy-lesson) 
- [What are HTTP Requests](http://www.jmarshall.com/easy/http/#whatis) 
- [A Beginner’s Guide to HTTP and REST](http://code.tutsplus.com/tutorials/a-beginners-guide-to-http-and-rest--net-16340) 
- [How HTTP Requests relates to Rails](http://dablog.rubypal.com/2008/11/24/restful-rails-for-the-restless) 
- [Quick Introduction To Rack](http://rubylearning.com/blog/a-quick-introduction-to-rack/) 
- [Very basic rack application example](https://gist.github.com/mattetti/1447058) 

#### Routes

- [Wikibooks - Short Rundown](http://en.wikibooks.org/wiki/Ruby_on_Rails/Routing#RESTful_routes) 
- [Restful Rails (advanced)](http://b-simple.de/download/restful_rails_en.pdf) 

#### ERB

- [Stuart Ellis’ Guide to .erb](http://www.stuartellis.eu/articles/erb/) 

### Miscellaneous

#### Documentation

- [Writing great documentation](http://jacobian.org/writing/great-documentation/) 

#### Optimization

- [Evan Travers : Workflow in Tmux](https://coderwall.com/p/_g2vpq) 

#### Pair Programming

- [Thoughts on programming](http://articles.coreyhaines.com/posts/thoughts-on-pair-programming/) 
- [Pair learning for educators](http://realsearchgroup.org/pairlearning/educators.php) 
- [The power of pair-programming in collaborative learning](https://www.ncwit.org/resources/pair-programming-box-power-collaborative-learning) 
- [Subliminal Collaborator: SublimeText v2 remote pair-programming plugin](https://github.com/nlloyd/SubliminalCollaborator) 

#### Regular Expressions

- [An interactive RegEx Tutorial](http://regexone.com/) 
- [The canonical RegEx reference](http://www.regular-expressions.info/) 
- Regular expression testers make writing regexes wayyy faster. 
    - Ruby: [Rubular](http://rubular.com/) 
    - JavaScript: [RegexPal](http://regexpal.com/) 

- [Thoughtbot Regular Expressions](http://robots.thoughtbot.com/back-to-basics-regular-expressions) 

#### Screencasts

- [Destroy All Software Screencasts](https://www.destroyallsoftware.com/screencasts) 

#### Books

- [The Pragmatic Programmer](http://orbis.library.yale.edu/vwebv/holdingsInfo?searchId=2565&recCount=50&recPointer=0&bibId=7167850) by Andrew Hunt 
- [The Little Schemer](http://orbis.library.yale.edu/vwebv/holdingsInfo?searchId=2585&recCount=50&recPointer=0&bibId=4742012) by Daniel Friedman  
- [Beautiful Code](http://orbis.library.yale.edu/vwebv/holdingsInfo?searchId=2596&recCount=50&recPointer=1&bibId=8034487) edited by Andy Oram and Greg Wilson 
- [Structure and Interpretation of Computer Systems](http://orbis.library.yale.edu/vwebv/holdingsInfo?searchId=2642&recCount=50&recPointer=6&bibId=3984874) by Harold Abelson 
- [The Turing Omnibus](http://orbis.library.yale.edu/vwebv/holdingsInfo?searchId=2624&recCount=50&recPointer=1&bibId=4633407) by A. K. Dewdney 
- [Working Effectively With Legacy Code](http://orbis.library.yale.edu/vwebv/holdingsInfo?searchId=2540&recCount=50&recPointer=0&bibId=7126255) by Michael Feathers 

#### UI and UX

- [The method still works - (37signals) UI Design](http://www.37signals.com/svn/posts/1681-the-method-still-works) User Interface / User Design / User Experience / Human Computer Interaction 
- [HCI Class](http://hci-class.org/) - excellent online course. It’s definitely worth watching the first couple (3?) of weeks’ lectures at least. (You can watch lectures if you click “preview course” even if you don’t sign up [although it’s free and riskless to sign up and keep track of your progress].) 
- [UX Crash Course](http://thehipperelement.com/post/75476711614/ux-crash-course-31-fundamentals) - a good online resource which goes through design fundamentals 
- Check out the “Foundations of UX” Lynda courses: 
    - [Prototyping](http://www.lynda.com/Web-Interaction-Design-tutorials/Foundations-UX-Prototyping/133349-2.html) 
    - [Logic and Content](http://www.lynda.com/Web-Interaction-Design-tutorials/Foundations-UX-Logic-Content/141156-2.html) 
    - [Information Architecture](http://www.lynda.com/Web-User-Experience-tutorials/Foundations-UX-Information-Architecture/122427-2.html) 
    - [Usability Testing](http://www.lynda.com/Web-User-Experience-tutorials/Foundations-UX-Usability-Testing/115428-2.html) 
    - [Accessibility](http://www.lynda.com/Web-Accessibility-tutorials/Foundations-UX-Accessibility/156957-2.html) 
    - [Content Strategy](http://www.lynda.com/Web-User-Experience-tutorials/Foundations-UX-Content-Strategy/114880-2.html) 

- And the “UX Design Tools” Lynda courses 
    - [Illustrator](http://www.lynda.com/Illustrator-tutorials/UX-Design-Tools-Illustrator/142068-2.html) 
    - [InDesign](http://www.lynda.com/InDesign-tutorials/UX-Design-Tools-InDesign/153985-2.html) 
    - [Photoshop](http://www.lynda.com/Photoshop-tutorials/UX-Design-Tools-Photoshop/142067-2.html) 

#### Other

- [How to be a program manager - Joel on Software](http://www.joelonsoftware.com/items/2009/03/09.html) 
- [Cheat Sheets](http://devcheatsheet.com/)

[Learning Resources are also on yalestc.github.io](http://yalestc.github.io/resources.html)