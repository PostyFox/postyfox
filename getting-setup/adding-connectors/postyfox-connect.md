---
description: Our browser plugin for connecting to websites which do not have an API
---

# PostyFox Connect

Some websites do not have an API we can use, so we have to use your logged in browser session to post on your behalf. PostyFox Connect is our browser plugin which securely transfers this session to your connector, meaning your actual login details _never_ get passed to us.

You will need PostyFox Connect for the following connectors:

* Artconomy
* FurAffinity
* Ko-fi
* Toyhouse
* X (Twitter)

**Installing PostyFox Connect**

PostyFox Connect is available for Chrome; simply head over to the [Chrome Web Store](https://chromewebstore.google.com/detail/postyfox-connect/kccmfbkgdchdlgnakfeidmffoiabchjl) and click Add to Chrome.

**Connecting your account**

1. Login to PostyFox, if you haven't already
2. In the same browser, login to the website you want to connect
3. Open PostyFox Connect from your browser's extensions menu
4. If you are asked, choose the website you want to connect
5. Click the Connect button

And that's it! If you don't already have a connector for the website, one will be added for you.

If you are not logged in to either PostyFox or the website, PostyFox Connect will let you know which one, and the button will take you to the right page to login.

{% hint style="info" %}
If you are using our development site, make sure you turn on the Dev switch in PostyFox Connect first.
{% endhint %}

You can test the connection by clicking on the Check auth button on your connector in PostyFox.

**What does it send?**

PostyFox Connect only sends the session cookies that are needed for the website you are connecting, along with the user agent of your browser, and only sends these to PostyFox. It does not save or display them, and your password is never sent.

{% hint style="warning" %}
These cookies allow us to post to the website as you. If at any point in the future you wish to remove our access, delete the connector in PostyFox and log out of the website; if the website has an option to log out of all sessions, use that.
{% endhint %}

**Reconnecting**

Your session will naturally expire, or may end if you log out of the website. When this happens your connector will show as "Not authenticated"; simply login to the website again and follow the same steps to reconnect it.

**Using a pairing token**

If you need to use a browser which isn't logged in to PostyFox, you can use a pairing token instead.

1. In PostyFox, start connecting (or reconnecting) the connector and click "Get a pairing token instead"
2. Copy the token; you need to use it within five minutes, and it can only be used once
3. In the other browser, login to the website you want to connect
4. Open PostyFox Connect, and open "Use a pairing token instead"
5. Paste in the token, and click "Connect with token"
