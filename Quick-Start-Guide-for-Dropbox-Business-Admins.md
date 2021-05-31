# What is the Watermint Toolbox

Watermint Toolbox is an open-sourced project created by one of our Dropbox Technical Architects, Takayuki Okazaki in Japan. While not officially supported by Dropbox, it was built to solve common requests from our customers, has been in development since 2016 and is currently being used by many Dropbox teams globally.
Even though this tool is not officially supported, the reason it was built was to help our customers solve complex requests and so feedback and improvement ideas are actively sought for incorporation into Watermint.

# Accessing the Watermint Toolbox

- Link to Watermint Toolbox project on Github is available here - https://github.com/watermint/toolbox
- You are welcome to pull and compile Watermint but for the most simplistic path to start using it, you can grab pre-compiled executables for Mac, Windows, Linux here - https://github.com/watermint/toolbox/releases/latest

# How to install the Watermint Toolbox

Download the pre-compiled executables from the [latest release page on GitHub](https://github.com/watermint/toolbox/releases/latest), that’s the fastest and simplest way to start using Watermint. After you have downloaded the zip file for your operating system, its simply a matter of unzipping the files onto your machine. 

# How to test run Watermint executable on Windows

1. In Windows, open a command prompt and cd to the directory which contains the Watermint executable
2. run `tbx.exe`and you should see the following output;

![If you get this sort of output, you’re ready to use the Watermint Toolbox](https://www.dropbox.com/s/crdh3oyy6vv0tol/quick-start-001.png?raw=1)

# How to test run Watermint application on Mac OS

1. In Mac OS, open a terminal window and cd to the directory which containts the Watermint executable.
2. run `./tbx` and you should see the following output;

![If you get this sort of output, you’re ready to use the Watermint Toolbox](https://www.dropbox.com/s/j99rhbcfp2t75mm/quick-start-002.png?raw=1)

# Connecting and running your first Watermint command

To get you up and running, the below steps will take you through connecting Watermint to your Dropbox team and also running a Watermint command to connect to your team.

Once you get this working, you can then move onto other Watermint commands for your Dropbox Team.


1. Once you have a command (or terminal) window open and you have changed to the directory that contains the tbx executable.
    a. For Windows, run `tbx.exe connect business_info`
    b. For Mac OS, run `./tbx connect business_info`
2. You should see the following;

![Connecting](https://www.dropbox.com/s/1agpebny018vlw4/quick-start-003.png?raw=1)

3. As it states in the listed three steps, copy the url and paste it into your web browser and you will get a prompt in your web browser to sign into Dropbox (if not signed in) and then a prompt to allow Watermint to connect to your Dropbox instance. 

![The prompt will look like this, click [Allow] to authorise the connection.](https://www.dropbox.com/s/ubkqvcfzntftk7u/quick-start-004.png?raw=1)

4. Once you have authorised the connection for Watermint you will receive a code to copy as shown below:

![Copy the code to your clipboard](https://www.dropbox.com/s/ogs9dujjmkgoz66/quick-start-005.png?raw=1)

5. return to your terminal or command prompt window and paste the code into the command prompt and hit [Enter] and you should get a response indicating that you have successfully connected to the team;

![This indicates you have connected to the team, and it will list the user you used to make the connection](https://www.dropbox.com/s/859j0ifmj7udiob/quick-start-006.png?raw=1)

Now that you have installed and tested Watermint, you can move onto more complex uses of the tool. A full list of available commands is available in the [readme.md file on the GitHub](https://github.com/watermint/toolbox/blob/master/README.md) project page.

