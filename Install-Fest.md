# Ruby and Rose Install Fest 2018

The following instructions will setup your laptop with the software and developer environment we'll need to develop a Ruby on Rails web application.

## Steps

1. Create a Github account ([link](https://github.com/join)).
    - Once you have a Github username (or you already had one), slack me your Github username (@sophia or @leah).
2. [Install the developer applications](#developer-applications) listed below
3. Follow the steps to [setup your developer environment](#developer-environment-setup)
	
## Developer Applications

- [Atom text editor](https://atom.io/)
- [Sublime text editor](https://www.sublimetext.com/)

## Developer Environment Setup

1. Install **Command Line Tools** through the Terminal application (you can find Terminal under `Applications/Utilities` on your laptop):

	```
	xcode-select --install
	```
	
	*PROTIP:* Run this installation step while plugged into an Ethernet internet cable (or do this step at home) because the office wifi limits the speed of xcode installation.
  
2. Clone your team's repo.

3. Run the following

	```
	cd ~/path-to-repo/repo-name
        ./script/setup.sh
	```
	
## So what did I just do?

We created an account with Github, an online service that allows us to manage, store, and view the history of our application code. You may have heard this in the office as our "[version source control](http://bloggytoons.com/posts/2013/10/10/git-kitchen-wchef-ramsay)." We'll interact with Github in this class through their website and the Github Desktop application you installed. 

We then installed the Atom text editor, which is what we'll use to write and edit our code. The advantage of a text editor is what you see is what you get, there are no hidden formatting characters or extra meta-data that would be produced by word processor software like Microsoft Word.

Finally we configured your laptop with the software needed to run a Ruby on Rails application locally. The highlights of the environment setup steps were:

  - Installing the Ruby programming language which allows us to write instructions to the computer that it can understand
  - Installing PostgreSQL, a database system that we'll use to store data produced by our web application
  - Installing the Ruby on Rails gem. Gems are a bundled folder of Ruby code that make sharing functionality easy (libraries or packages are synonymous to this concept in other programming languages). Ruby on Rails is a web application framework, meaning that it's a bunch of code written in Ruby that allows us to create a web application.  
