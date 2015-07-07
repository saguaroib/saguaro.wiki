==========================
=Basic Installation Guide=
==========================
This guide assumes you have a host already and know how to upload it and make MySQL databases. If you do not know how to do this, please do not ask me.
I'm all for helping people, but there's a certain point where you need to learn on your own. Google is your friend here.

You'll need to edit config.php in a text editor. Don't even think of using notepad because chances are it won't show the formatting and it'll look like a huge chunk of text, which is bad. I recommend notepad ++ for windows, and SciTE for linux, which are what I use. Anyway, once you have the config file open, the settings are pretty self explanatory, just go line by line and set everything to how you want it/need it. The actual "setting" part, where you specify the option you want will be between two ' marks. Also if you're entering something in like a sentence in some of the settings, and you want to use a ' mark like in "can't", type it like "can\'t" or else your setup won't work.

After you have everything set up, upload everything to your server and change the permissions on the following folders to 777(have all 9 boxes checked):
whatever_folder_you're_putting_everything_in/
src/
thumb/
Then go in your browser and open imgboard.php(the one on your server, not your computer). If you have everything set up right, it'll generate an index.html and you can post.