# This will guide you through setting this project up locally.

## 1 - Before Setting up the Jekyll environment:

1. Install and setup GitHub and clone the blog repo.
2. Switch the blog repo to the `gh-pages` branch.
3. Install [VS Code](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=2ahUKEwjN_v7zjL3mAhW0RxUIHQNDAfEQFjAAegQIDxAC&url=https%3A%2F%2Fcode.visualstudio.com%2F&usg=AOvVaw15O90sm1ios8AUpw56hCml). (Also install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) and [Beautify](https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify) extensions.)



## 2 - Install a local version of Rubyn and Home-brew

This will mean we are not using the system version and will have write access.

Follow the instructions here [Jekyll on MacOS](https://jekyllrb.com/docs/installation/macos/) up to the point where you have installed Ruby. 



## 3 - Changing the Ruby path

This was one of the most challenging aspects when setting this it's not clearly explained in the Jekyll instructions. Furthermore the MacOS move from Bash to ZSH made this more complicated to figure out.

In order to do this, simply edit the terminal configuration/path file.

This can be done with a command line app called Nano. 

More detailed instructions detailing this process are [here](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-and-set-up-a-local-programming-environment-on-macos)


### Step 1
Create or open the file `~/.zprofile` with the text editor nano using the nano command:

`$ nano ~/.zprofile`


### Step 2
Once the file opens up in the Terminal window, add the following lines to the end of the file:

`# Add Homebrew's executable directory to the front of the PATH`

`export PATH=/usr/local/opt/ruby/bin:$PATH`

The first line is a comment that will help you remember what this does if you open this file in the future.

To save your changes, hold down the `CTRL` key and the letter `O`, and when prompted, press the `ENTER` key. Then exit the editor by holding the `CTRL` key and pressing `X`. This will return you to the Terminal prompt.


### Step 3
To activate these changes, execute this command:

`$ source ~/.zprofile`

Finally, restart Terminal

Once you have done this, the changes you have made to the PATH environment variable will take effect. They’ll be set correctly when you log in again in the future, as the `.zprofile` file is executed automatically when you open the Terminal app.

Check the changes have taken effect with this command `which ruby`. The instance listed should be in the `/usr/local/opt/ruby/` folder.


## 4 Installing Jekyll

Follow the instructions here [Jekyll on MacOS](https://jekyllrb.com/docs/installation/macos/). Pick up at the "**Install Jekyll**" section. Make sure you follow the instructions for a **local install**.

One step in the guide is not obvious - but you need to add another line to the Path file (.zprofile) we edited earlier.

Add the following to the end of the path file with Nano. If the major or point version of Ruby changes you will need to update the string (e.g. 2.6 - to 2.7):

`export PATH=$HOME/.gem/ruby/2.6.0/bin:$PATH`


## Troubleshooting

If you see the following message when first trying to serve the blog - "_You have already activated X but your Gemfile requires Y_".

This is basically telling you that the version of Jekyll installed is newer than the version specified in the Gem file.

It is possible to get round this by using the command bundle `$ exec jekyll serve`  

In order to fix this entirely, you can update Jekyll by:
1. Changing the Jekyll version in the Gemfile file in the repo
2. Running `$ bundle update jekyll`
