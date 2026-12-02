# Discord (Webhook)

{% hint style="warning" %}
The Discord connector _should_ work ... but needs more testing. If you hit any problems, please let us know!
{% endhint %}

The Discord connector posts to a channel through the use of a "Webhook" which you will need to create on your server. You will need to have permission to manage webhooks on the server to do this.

You can find the option for this in Discord under Server Settings, Integrations, Webhooks; click New Webhook, choose the channel you want to post to, then click Copy Webhook URL. Discord have a guide for this [here](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks).

{% hint style="warning" %}
Anyone with the webhook URL can post to your channel; you will want to copy it straight into PostyFox. We do not recommend keeping it saved anywhere to avoid it being compromised.
{% endhint %}

<figure><img src="../../.gitbook/assets/add-discord.png" alt="The Add Discord connector window, with the Webhook URL box"><figcaption></figcaption></figure>

Add the URL into the Webhook URL box.

Ensure that you enable the Connector; if at any point in the future you wish to globally disable this connector without removing it, you can toggle the Enabled option.

When you are done, click Save connector.

If you want to post to more than one channel, create a webhook for each channel and add a connector for each one.

**Posting to Discord**

* Posts can be up to 2000 characters; anything over this is cut off. If you add a title, it is included in this and shown in bold at the top.
* Tags are added into the text, as Discord does not have anywhere else to put them.
