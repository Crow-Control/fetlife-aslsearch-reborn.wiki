## Frequently Asked Questions

Before you report a new issue with FetLife Age/Sex/Location Search, please check to ensure your question is not already addressed in the list below or an issue already exists.

* [Why don't I get any results?](#why-dont-i-get-any-results)
* [Searching seems to take forever?!](#searching-seems-to-take-forever)
* [Can I search in a location other than my own city, state, or country?](#can-i-search-in-a-location-other-than-my-own-city-state-or-country)
* [I used this script and FetLife banned my account. What gives?](#i-used-this-script-and-fetlife-banned-my-account-what-gives)

### Why dont I get any results?

There are a few options:
1. The Fetlife ASL-Search database (the big book of ASL-Search) doesn't include any persons with your "requirements" yet
2. You are simply searching for someone/something that doesn't exists
3. You made a mistake in entering a location

The solutions is as follows:
1. Keep using the plugin, spread it amongs your friends and the database will fill itself eventually with the people you want
2. Deal with it.
3. See: [Can I search in a location other than my own city, state, or country?](#can-i-search-in-a-location-other-than-my-own-city-state-or-country)

### Searching seems to take forever?!

Yes, searching with Fetlife ASLSearchs may take a while... Minutes even.
It, for some odd reason, uses Google Scripts and Google Sheets to process and store data and thats not the best idea ever.
Just wait for it, grab a coffee... If its not done in 3 minutes try again. Still nothing? please post an Issue-Report!

### Can I search in a location other than my own city, state, or country?

Yes. The original FetLife Age/Sex/Location Search didn't provide an interface for you to choose a location directly, but this Reborn Edition does. However, the location fields can be tricky for some. They are case-sensitive and the value you enter is matched against only one location field (either city, state/province, or country). This means you can only search for one of these at a time.

For example, say you want to find profiles listed as being in "Baltimore, Maryland, United States." The best way to search for this location is to enter `Baltimore` in the location text box. Notice the proper capitalization! Similarly, if you want to find profiles of anyone in the State of Maine, enter `Maine` and again pay attention to proper capitalization. This may also return some results of profiles listed as being in a *city* named "Maine," but hopefully you can put up with a tiny bit of imperfection. I may be able to fix this issue in a future version of this script, so be sure to keep your script updated.

### I used this script and FetLife banned my account. What gives?

You're probably confusing this script with a different FetLife ASL Search script. There are a huge number of copy-cat scripts out on the Web, and many of them are unable to search stealthily. This script is *immune* from FetLife's auto-ban because the way it works remains 100% invisible to FetLife.

For some reason, FetLife decided to start automatically banning accounts that they suspect use tools they disapprove of even if those tools make your FetLife experience more of what you want it to be. They do this by trying to detect add-ons that "crawl" their website, that is, tools that load many pages at once. FetLife A/S/L Search (Reborn Edition) is undetectable by FetLife because it doesn't load any pages you don't. Unlike the many immitations of this script, FetLife A/S/L Search (Reborn) *does not crawl FetLife* and so using it is completely safe.

If you're still using the old, original version of this script or installed one that a lot of other folks copied, however, your account may have been banned for "crawling" even if you weren't *actually* crawling. (FetLife's detection system just makes a best-guess, they're not exactly very sophisticated.) The good news is that if you email the FetLife carebears you might be able to convince them to reactivate your account. It's important that you insist you were not using any unapproved tools to increase your chances of getting your account reactivated.

FetLife A/S/L Search (Reborn Edition) also includes a "Legacy search" mode. Using that mode is generally discouraged because the Reborn mode is faster and safer. But if you do insist on using the old "crawler" search method, this script includes an "Online search speed: Wait X seconds per page" option that lets you control how quickly your search proceeds. The higher (more stealthy) you set this value, the safer your account, but the slower your searches will be.

### Is this legal? Will I get in trouble for using this?

FetLife A/S/L Search (Exteded Edition) is completely legal and safe to use.
