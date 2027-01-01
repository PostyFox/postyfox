# Connector problems

If a Connector isn't working, start by clicking Check auth on it. If it is not authenticated, click Edit and then reconnect it.

Here are some of the errors you might see, and what to do about them:

* "session is not logged in" - your session with the website has expired; login to the website again, and reconnect using [PostyFox Connect](../getting-setup/adding-connectors/postyfox-connect.md)
* "rejected the access token" or "missing credentials" - we no longer have access to your account; click Edit on the Connector and reconnect it
* "Authorisation was not completed" - the login was closed or cancelled before it finished; try again
* "OAuth is not available for this connector" - check you have entered the correct instance address, and if you have, contact your instance administrator
* "boosting needs a newer Studiofed permission" - you connected Studiofed before we added boosts; click Edit on the Connector and reconnect it
* "The account chosen to repost this is no longer available" - the other account you picked to repost from has been removed or disabled
* "Cloudflare keeps re-challenging" - Cloudflare is blocking us from the website, and trying again is unlikely to help; please [let us know](bugs-...-issues.md)
* "app credentials not configured" - the PostyFox instance you are using has not been set up for this Connector; contact the administrator of the instance
* "requires a title", "requires a content rating" or similar - add what is missing, and post again
* "form token was not found" - the website has probably changed something; please [let us know](bugs-...-issues.md)
* "failed with HTTP" and a number - the website rejected our request, or might be having problems; try again later

If you are still stuck, please [let us know](bugs-...-issues.md), and be sure to give us the Post id from the Post status page.
