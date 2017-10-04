# Ruby and Rose Install Fest 2017

The following instructions will setup your laptop with the software and developer environment we'll need to develop a Ruby on Rails web application.

## Steps

1. Create a Github account ([link](https://github.com/join)).
    - Once you have a Github username (or you already had one), slack me your Github username (@adrian).
2. [Install the developer applications](#developer-applications) listed below
3. Follow the steps to [setup your developer environment](#developer-environment-setup)
	
## Developer Applications

- [Atom text editor](https://atom.io/)
- [Github Desktop application](https://desktop.github.com/)

## Developer Environment Setup

1. Install **Command Line Tools** through the Terminal application (you can find Terminal under `Applications/Utilities` on your laptop):

	```
	xcode-select --install
	```
	
	*PROTIP:* Run this installation step while plugged into an Ethernet internet cable (or do this step at home) because the office wifi limits the speed of xcode installation.
  
2. Install **Homebrew** through the Terminal application:
	
	```
	ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
	```

	The Terminal application will ask for your laptop password. One thing to note is when typing in your password, the Terminal application will not show any characters being typed in.
  
3. Install **rbenv** through the Terminal application:

	```
	brew update
	```
	
	```
	brew install rbenv
	```
	
	```
	echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
	```
	
	```
	source ~/.bash_profile
	```
	
4. Build the **Ruby** language with **rbenv** in the Terminal (this might take awhile):

	```
	rbenv install 2.3.1
	```
	
	If you got “OpenSSL::SSL::SSLError: … : certificate verify failed” error, try it this way.
	
	```
	brew install curl-ca-bundle
	```
	
	```
	cp /usr/local/opt/curl-ca-bundle/share/ca-bundle.crt `ruby -ropenssl -e 'puts OpenSSL::X509::DEFAULT_CERT_FILE'`
	```

5. Set the default **Ruby** version in the Terminal:

	```
	rbenv global 2.3.1
	```
	
6. Install the **Ruby on Rails gem** in the Terminal:

	```
	gem install rails -v 5.1.4 --no-document
	```
	
7. Install **PostgreSQL** and start the database server:

	```
	brew install postgres
	```
	
	```
	brew services start postgresql
	```

## So what did I just do?

We created an account with Github, an online service that allows us to manage, store, and view the history of our application code. You may have heard this in the office as our "[version source control](http://bloggytoons.com/posts/2013/10/10/git-kitchen-wchef-ramsay)." We'll interact with Github in this class through their website and the Github Desktop application you installed. 

We then installed the Atom text editor, which is what we'll use to write and edit our code. The advantage of a text editor is what you see is what you get, there are no hidden formatting characters or extra meta-data that would be produced by word processor software like Microsoft Word.

Finally we configured your laptop with the software needed to run a Ruby on Rails application locally. The highlights of the environment setup steps were:

  - Installing the Ruby programming language which allows us to write instructions to the computer that it can understand
  - Installing PostgreSQL, a database system that we'll use to store data produced by our web application
  - Installing the Ruby on Rails gem. Gems are a bundled folder of Ruby code that make sharing functionality easy (libraries or packages are synonymous to this concept in other programming languages). Ruby on Rails is a web application framework, meaning that it's a bunch of code written in Ruby that allows us to create a web application.  

These install steps were influenced by the [RailsGirls](http://guides.railsgirls.com/install) installation instructions.