---
description: Aka how to add a destination website you want to post content to
---

# Adding Connectors

<figure><img src="../../.gitbook/assets/dashboard.png" alt="The PostyFox dashboard, with the menu on the left and the Your connectors box on the right"><figcaption></figcaption></figure>

There is no limit to how many connectors you add to your account, or use in a single posting.

At this time, PostyFox currently supports:

* Akkoma
* Bluesky
* Friendica
* GoToSocial
* Hometown
* Iceshrimp
* LinkedIn
* Mastodon
* Pixelfed
* Studiofed
* Telegram
* Tumblr
* X (Twitter) (unofficial)

The following _should_ work ... but need more testing:

* Artconomy
* DeviantArt
* Discord (via Webhooks)
* Inkbunny
* Ko-fi
* Pleroma
* SoFurry

The following are in place, but we are waiting on something before you can rely on them:

* FurAffinity (posting from our hosted instance is currently being blocked by Cloudflare)
* Instagram (waiting on Meta to sign off on our integration)
* Toyhouse (our testing is currently blocked)

{% hint style="danger" %}
_PostyFox does now support X (Twitter), but **NOT** through their official API, as they want fairly chunky sums of money in order to do any integration against it. Posting this way goes against the X terms of service, and they may suspend or ban your account. Please read the_ [_X (Twitter)_](x-twitter.md) _page before you connect one!_
{% endhint %}

{% hint style="info" %}
Where possible, we will never take a username / password from you to be held on the platform, and instead use things like OAuth which will give us a token - which you can revoke at any time.

Connectors such as FurAffinity do not support APIs, and we have to resort to degrees of automation to get things to post, and as such, we have a [PostyFox Connect](postyfox-connect.md) browser plugin for Chrome which securely transfers your authentication cookie to your connector, meaning your actual login details _never_ get passed to us, and indeed, your session naturally expires.
{% endhint %}

To add a new connector to your account after logging in, there are two paths you can follow:

1. Click Connectors on the left, then Add connector up the top right.\
   -OR-
2. Click Manage in the "Your connectors" box on the right of the Dashboard, then click Add connector up the top right.

You can test your Connectors can authenticate once you have added (and saved!) them by clicking on the Check auth button.

<figure><img src="../../.gitbook/assets/card-check-auth.png" alt="A Bluesky connector card showing the Check auth button"><figcaption></figcaption></figure>

If things are a-ok, you will see "Authenticated"

<figure><img src="../../.gitbook/assets/card-authenticated.png" alt="A Bluesky connector card showing Authenticated"><figcaption></figcaption></figure>

If not, have a look at [Connector problems](../../i-need-help/connector-problems.md).
