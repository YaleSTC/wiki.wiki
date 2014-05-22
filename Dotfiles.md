##What are dotfiles?
* [What happens when I log in?](http://teaching.idallen.com/cst8207/13w/notes/350_startup_files.html)
* Bash profile intro http://web.physics.ucsb.edu/~pcs/apps/bash/intro-bash.html
* Advanced - storing them on github http://dotfiles.github.io/ (new developers should just use bash)
- [Maria's Presentation 2013](https://docs.google.com/a/yale.edu/presentation/d/1pMwYgHE_O7bXzc4skrPFuYE9u92dtDyYc2xN1QdWGCQ/edit#slide=id.gd46e5ba4_020)

##Some Features
* Here are some things you can get the command line to do via your .bash_profile file.
  * autocompletion
    * tab autocompletion
    * press up arrow to see previous commands
    * press up arrow to see previous commands that begin with the letters you've typed so far
  * prompt
    * prompt displays your git branch name and status
    * prompt displays differently - burger instead of $, line break, right-justified text somewhere, etc (some are easier than others)
    * prompt displays more information about the current directory
    * prompt displays your current ruby version (from rbenv)


##Examples
- Ones that use zsh (advanced, nobody should do this until months of programming)
  - [Holman's Dotfiles](https://github.com/holman/dotfiles) - a model for storing dotfiles on github. [blog post](http://zachholman.com/2010/08/dotfiles-are-meant-to-be-forked/)
  - [Casey's Dotfiles](https://github.com/caseywatts/dotfiles) - based on Holman's structure
  - [Thoughtbot's Dotfiles](https://github.com/thoughtbot/dotfiles)
- Ones that use bash
  - [Adam's Dotfiles](https://github.com/adambray/dotfiles) - based on Fresh dotfiles. See [Fresh](http://freshshell.com/) and their [github](https://github.com/freshshell/fresh)
  - ["Fresh" Dotfiles](https://github.com/jasoncodes/dotfiles/) - another model for storing dotfiles


##Specific Tips
- [Git in Bash Prompt](http://code-worrier.com/blog/git-branch-in-bash-prompt/)
- [Changing Command Prompt](http://www.cyberciti.biz/tips/howto-linux-unix-bash-shell-setup-prompt.html)
