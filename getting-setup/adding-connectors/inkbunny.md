# Inkbunny

{% hint style="warning" %}
The Inkbunny connector _should_ work ... but needs more testing. If you hit any problems, please let us know!
{% endhint %}

Inkbunny does not support OAuth, so the connector logs in with your Inkbunny username and password. Before adding it, turn on "Enable API Access" in your [Inkbunny account settings](https://inkbunny.net/account.php), or the login will be refused.

Enter your Username and Password, and click Save connector.

<figure><img src="../../.gitbook/assets/add-inkbunny.png" alt="The Add Inkbunny connector window, with the Username and Password boxes"><figcaption></figcaption></figure>

{% hint style="info" %}
PostyFox uses your password once, to start a session with Inkbunny, and then deletes it; only the session is kept. We keep the session active for you, but if it ever expires, click Edit on the Connector and enter your password again.
{% endhint %}

Ensure that you enable the Connector; if at any point in the future you wish to globally disable this connector without removing it, you can toggle the Enabled option.

**Posting to Inkbunny**

* Every post needs a title, a rating and at least one image. You can attach up to 10 images.
* Images can be JPEG, PNG or GIF. Videos are not supported.
* Spaces in tags are turned into underscores, as Inkbunny expects.
* Inkbunny rates posts with content tags rather than a single rating. By default the rating picks them for you: General adds none, Mature adds Nudity, Adult adds Sexual Themes, and Extreme adds Sexual Themes and Strong Violence. If you choose any content tags yourself on a post, those are used instead.

You can also choose the type (Sketch, Comic, Character Sheet and so on), Scraps, notifying watchers, friends only and hiding from guests for each post.
