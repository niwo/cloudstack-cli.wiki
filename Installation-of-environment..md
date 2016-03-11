I wanted to share a little bit of experience in setting up the environment.  there are several different environment into which you may install this software:  Linux, Mac OSX, and Windows.  For Linux and Mac, Ruby is fairly straightforward to find and install, and after, then adding via Ruby Gems the Cloudstack_Client and the Cloudstack-CLI.
However, to install the Cloudstack Client and Cloudstack CLI programs on a Windows computer, I went over to RubyInstallers on the internet and installed the Ruby programming language.  On my computer, setup installed Ruby onto my C: drive to the folder C:\Ruby22-x64.  Options during installation are as follows:
•	Select:  Install Tcl/Tk support.
•	Select:  Add Ruby Executables to your PATH
•	Select:  Associate .rb and .rbw files with this Ruby installation

Next you will need to install RubyGems:
•	$ gem install rubygems-update  		# again, might need to be admin/root
•	$ update_rubygems              		# ... here too

If you don't have any RubyGems installed, there is still the pre-gem approach to getting software, doing it manually: 
•	Download from https://rubygems.org/pages/download#formats
•	Unpack into a directory and cd there
•	Install with: ruby setup.rb (you may need admin/root privilege)

Install DevKit.   
Download DevKit from the RubyInstaller page at http://rubyinstaller.org/downloads/
When the download is finished, double click the file and you will be asked where to extract the files. I created “DevKit” directory in my user home directory. (You’ll probably need to create this folder first by clicking “Make New Folder”).

Now open the Command Prompt and enter the following commands:
•	chdir DevKit (i.e., c:\users\dave\DevKit)
•	ruby dk.rb init
•	ruby dk.rb install

Now, install the Cloudstack Client and the Cloudstack CLI.  The minimum working version of the software is v1.2.7.  My current version of the software is 1.3.1.
•	gem install cloudstack_client
•	gem install cloudstack-cli

So you understand, cloudstack_client is the software which actually speaks via API commands with your CloudStack environment.  Cloudstack-CLI is the 'user' software which provides you commands you can issue from your computer, and then takes the commands you type in, translates them, and sends them to Cloudstack_client.  Cloudstack_client then transmits these commands securely over the network or over the internet to the cloudstack server.

Now you can begin configuring your Cloudstack-CLI environment to interact with your Cloud Account.  Before starting the process, you need to have your API and Secret keys …
•	cs environment add
o	CMS2 URL:  https://www.cloud.bt.com:443/portal/client/apis/ccp1
o	CMS4 URL:  https://ccp.cloud.bt.com/client/api
•	Enter your user’s API Key
•	Enter your user’s Secret Key
