# Ruby and Rose Install Fest 2017

The following instructions will setup your laptop with the software and developer environment we'll need to develop a Ruby on Rails web application.

## Steps

1. Create a Github account ([link](https://github.com/join)).
    - Once you have a Github username (or you already had one), slack me your Github username (@adrian).
2. [Install the developer applications](#Developer-Applications) listed below
3. Follow the steps to [setup your developer environment](#Developer-Environment-Setup)
	
## Developer Applications

- [Atom text editor](https://atom.io/)
- [Github Desktop application](https://desktop.github.com/)

## Developer Environment Setup

1. Install Command line tools through the Terminal application:

	```
	xcode-select --install
	```
	
	*PROTIP:* Run this installation step while plugged into an Ethernet internet cable (or do this step at home) because the office wifi limits the speed of xcode installation.
  
2. Install Homebrew through the Terminal application:
	
	```
	ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
	```
  
3. Install rbenv through the Terminal application:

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
	
4. Build Ruby with rbenv in the Terminal (this might take awhile):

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

5. Set default Ruby in the Terminal:

	```
	rbenv global 2.3.1
	```
	
6. Install rails in the Terminal:

	```
	gem install rails -v 5.1.4 --no-document
	```
	
These steps were influenced by the [RailsGirls](http://guides.railsgirls.com/install) installation instructions.