# X (Twitter)

{% hint style="danger" %}
X has no free posting API, so PostyFox posts through your logged in browser session using the open source [Rettiwt-API](https://github.com/Rishikant181/Rettiwt-API#readme) library. This goes against the X terms of service on automated access, and they may suspend or ban your account. **Only connect an account you can afford to lose!**
{% endhint %}

{% hint style="warning" %}
The X connector _should_ work ... but needs more testing. If you hit any problems, please let us know!
{% endhint %}

The X connector authenticates to your account through the PostyFox Connect browser plugin.

<figure><img src="../../.gitbook/assets/add-x.png" alt="The Add X connector window, with the Save &#x26; connect X button"><figcaption></figcaption></figure>

To connect your account, follow the steps on the [PostyFox Connect](postyfox-connect.md) page.

Ensure that you enable the Connector; if at any point in the future you wish to globally disable this connector without removing it, you can toggle the Enabled option.

When you are done, click Save connector.

**Posting to X**

* Posts can be up to 280 characters, and need text or an image.
* You can attach up to four images, which can be JPEG, PNG or WebP. Videos are not supported.
* Tags are added into the text, as X does not have anywhere else to put them.
