---
description: Write once, deliver everywhere!
---

# Creating a post

Once you have added (and enabled!) at least one Connector, you are ready to post. Click New post or Compose on the left to get started.

<figure><img src="../.gitbook/assets/compose.png" alt="The Compose page, with the Content box and the Deliver to list"><figcaption></figcaption></figure>

1. Enter a title if you want one; some Connectors need it, and others will ignore it
2. Write your post in the Description box
3. Add any tags, separated by commas
4. Upload any media
5. Select where you want it to go under Deliver to
6. Set any options for the Connectors you have selected
7. Click Post now

And that's it! We will let you know on the page if a Connector you have selected needs something else before you can post.

{% hint style="info" %}
The character count is based on the tightest limit of the Connectors you have selected. You can go over it, but your post may be truncated or rejected, unless you split it into a thread.
{% endhint %}

**Long posts**

Bluesky, X and the Fediverse Connectors (such as Mastodon) can split a long post into a thread. Set "Long posts" to "Split into a thread" in the options for each Connector you want it on; anything that fits the limit is still sent as a single post.

We split between paragraphs where we can, then sentences, then words. Your media goes on the first post.

**Tags**

Some Connectors do not have anywhere to put tags, so we add them to your text as hashtags instead. Put `{tags}` into your text where you want them to appear, or leave it out and they will be added to the end.

If there isn't enough room for all of your tags, we will drop tags from the end until it fits. Tags never add an extra post to a thread.

If you use the same tags often, you can save them as [Tag presets](templates-and-tag-presets.md).

**Media**

Click Upload to add your media; files can be up to 30 MB on our hosted instance. Please add alt text to your images wherever you can!

If you add several images, select "Set as default" on the one you want used by Connectors which only accept a single image. If a Connector accepts fewer files than you have added, the rest are dropped.

Images which are too large for a Connector will be automatically resized.

Some Connectors only accept certain shapes of image. Click "Set crop or padding" to choose how to fit it, and pick a Shape if you want a specific one:

* Pad adds space around your image, which can be transparent or a colour. Transparent becomes white on platforms that only accept JPEG.
* Crop lets you choose which part of your image to use.

Instagram crops every image in a post to the shape of the first one. We will warn you if yours don't match, so you can pad or crop them yourself.

Mastodon style servers crop the previews of your images. Click "Set focal point" and choose the spot you want to keep in view.

**Content rating**

For Connectors which support it, you can choose a rating of General, Mature, Adult or Extreme. Some Connectors will need you to choose one before you can post. You can set a default rating on the Connector itself.

{% hint style="info" %}
Not every website has all four ratings, so we use the closest match. For example, SoFurry does not have Extreme, so it will be posted as Adult.
{% endhint %}

**Connector options**

Many Connectors have their own options, such as a category, folder or content warning. Anything you leave unset uses the platform's own default.

**Automation**

You can automatically repost or delete your post after a delay. This is set for each Connector:

* "Repost after a delay" is available for Bluesky, Studiofed and the Fediverse Connectors (such as Mastodon)
* "Delete after a delay" is available for Bluesky, Studiofed, the Fediverse Connectors, Inkbunny, Tumblr, Discord, Telegram and LinkedIn

The delay is in hours, and starts from when your post is delivered. If you change your mind, you can cancel it from the Post status page.

If you have more than one account connected, you can also repost from the others. Tick them under "Also repost from your other accounts", and set how many minutes after delivery each one should repost:

* Bluesky posts can be reposted by your other Bluesky accounts
* Fediverse and Studiofed posts can be reposted by any of your Fediverse accounts, even on a different server
* Studiofed accounts can only repost Studiofed posts from the same server

If you want to do more than this, such as posting a reminder, have a look at [Sequences](sequences.md).

**Scheduling and drafts**

If you don't want to post right now, enter a date and time under "Schedule for later" and click Schedule post.

If you are not finished, click Save draft. You will find it on the Posts page when you are ready to come back to it.

You can still [edit a scheduled post](managing-your-posts.md) up until it starts being sent.

**The "Sent using PostyFox" line**

If "Include advertising line" is turned on in your Settings, we add this to the end of your posts. It is left off if it would take your post over the character limit.
