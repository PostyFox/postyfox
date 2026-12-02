# Telegram

Adding a Telegram connector to your account is one of the few connectors which exposes our multi-target capability; where you are able to authenticate once, and target multiple channels or groups.

To add a Telegram connector, you will need to provide your Phone Number that your Telegram account is associated to.

<figure><img src="../../.gitbook/assets/add-telegram.png" alt="The Add Telegram connector window, with the Phone number box"><figcaption></figcaption></figure>

{% hint style="info" %}
We **strongly** recommend that all Telegram users have 2FA enabled to prevent account abuse and hijack, and fully support 2FA functionality. We will take your 2FA password during the account addition, and exchange this for a secure code with Telegram allowing us to post on your behalf. A combination of your authorisation to our application (which can be revoked at any time), and this code provide our access. We never store your password.
{% endhint %}

Be sure to enter your phone number in international format; for example, in the UK the prefix is +44, and you drop the leading zero of the number.

Ensure that you enable the Connector; if at any point in the future you wish to globally disable this connector without removing it, you can toggle the Enabled option.

Once done, click Save connector.

<figure><img src="../../.gitbook/assets/card-telegram.png" alt="A Telegram connector card, showing the Check auth, Edit, Targets and Log in buttons"><figcaption></figcaption></figure>

Assuming you have 2FA enabled, click Log in. This will start the authentication process.

<figure><img src="../../.gitbook/assets/image (9).png" alt="The Telegram login window, asking for your verification code"><figcaption></figcaption></figure>

At this point, Telegram will have sent you a code - enter it and click Continue.

You will receive another prompt for your Telegram 2FA Password or Phrase - this will be the same 2FA Password or Phrase that you enter when you re-install Telegram. If you get this wrong, your authentication will fail, however, you can click "Log in" to start the process again.

**Selecting your posting targets**

Once you have successfully added your Telegram connector, you need to specify where you want your posts to potentially go - you add your targets, then you can select which targets you want to use for each post you create.

To add your initial targets, simply click "Targets" on the Telegram connector; a window will open once your available channel and group list has been retrieved allowing you to select one or more.
