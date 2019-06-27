Welcome to the Enchiridion wiki!

This mod gives you the ability to make custom books for your mod packs. It has some of the best in-game tools I've seen . . . and some of the worst documentation to help you use them. If you are having trouble I hope this page can help. 

**_Creating Your First Book_**

(1) When you open the enchiridion tab in creative you will see two copies of what seems to be the same book. Put this in your inventory and use it to open a small screen that lets you name your book. 

(2) Go look for your book . . . actually, don't. You will be frustrated and confused. You see the mod doesn't currently have code to actually LOAD your new book into memory so you're going to have to log out and reload the game. 

(3) Now go to the Enchiridion tab and grab your book . . . It really did get created but if you don't know to reload you'll be extremely frustrated and think this mod is completely buggy. 

**_Editing Your Book_**

(1) Check and make sure your graphics settings have the screen set to at least normal size, if it's on auto and you have high-resolution Minecraft often shrinks things and this can lead to you not being able to see the editing tools. 

(2) Shift-Click to open your book in edit mode. You should see tools for placing text, graphics, recipes, etc . . . laid out along the top of your book, and along the left side of the screen will be a list of assets you've created for this page. It's set up a lot like many popular graphics programs . . .

(3) You've grabbed your first line of text and it shows up with a standard set of words that you don't want . . . and now you've noticed that you don't seem to have any buttons to format the text . . . Don't worry. This is where documentation comes to the rescue again. Enchiridion uses standard BBCode to format the text . . . sort of imagine that you are running a bulletin board back in the early 90s. If you are too young to remember those days here is a link:

https://en.wikipedia.org/wiki/BBCode

(3) Once you finish your text and click away the text becomes an image you can resize and move just as if you were using a popular graphics program. To edit your text find the element on the list and quickly hide it and then bring it back, then click on your text. I know I'm not describing the process well but you should be able to figure it out fairly easily. 

(4) If you want to start a new page you can't just turn the page using the arrows . . . you should see a bar with little colored slices along the bottom of your books, those are the potential pages . . . just select the second one to keep going . . . and of course, once you've made a page you can quickly jump back to it by clicking it's little slice again. . . 

(5) Once you are done with your book go to the Configuration file for your book. It's in the folder "config/Enchiridion/books" and change the setting "isLocked" to true. Once you are completely done making books, or before you ship your pack you also should change this setting in the main config file to false:

    # Enables editing of books that aren't locked [default: true]
    B:"Enable Editing"=true


