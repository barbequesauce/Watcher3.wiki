Watcher currently has the ability to sync an IMDB watchlist, with plans to add more services in the future.

## IMDB ##

Watcher is able to pull movies from and IMDB watch list and automatically add them with the default Quality settings.

Unfortunately, IMDB does not make their RSS urls obvious, so this short guide will help you find the correct url.

You may use a separate list than the main Watchlist on IMDB.

#### Main Watchlist ####
* Open `http://www.imdb.com/` in your browser and sign in.
* On the top bar, click on `Watchlist`. You will be taken to a website with a url similar to `http://www.imdb.com/user/ur00000000/watchlist?ref_=wt_nv_wl_all_0`
* Copy the first half of the url: `http://www.imdb.com/user/ur00000000/watchlist` and change the `www` to `rss`
* Enter your new url `http://rss.imdb.com/user/ur00000000/watchlist` into Watcher.
* Restart Watcher to enable to scheduler to automatically sync. The first sync will occur approximately 5 minutes after Watcher start.

#### Using a different list ####
* Open `http://www.imdb.com/` in your browser and sign in.
* On the top bar to the right, click on your username. You will be taken to your IMDB profile page.
* Find the section labeled **Your Lists** and click on the title of your desired list.
* Click on the rss ![](http://i.imgur.com/L4A2yPY.gif) icon near the top-right corner of the list.
* You will be taken to a url similar to `http://rss.imdb.com/list/ls000000000/`. Copy this to Watcher.
* Restart Watcher to enable to scheduler to automatically sync. The first sync will occur approximately 5 minutes after Watcher start.
