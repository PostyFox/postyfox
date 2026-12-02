# Pixelfed

The Pixelfed connector authenticates to your account through OAuth; if you encounter any issues connecting to your chosen Pixelfed instance, please contact the instance administrator to ensure that the passport keys are correctly configured on the server.

<figure><img src="../../.gitbook/assets/add-pixelfed.png" alt="The Add Pixelfed connector window, with the Instance URL box and the Save &#x26; connect Pixelfed button"><figcaption></figcaption></figure>

To get started, enter your instance address and click "Save & connect Pixelfed".

You'll get a popup from your instance, and if you are not already logged in you will need to login; then you will be greeted with an authorisation request like the following:

<figure><img src="../../.gitbook/assets/image (6).png" alt="The Pixelfed Authorize PostyFox page, with Authorize and Cancel buttons"><figcaption></figcaption></figure>

Click Authorize, and you are done!

Ensure that you enable the Connector; if at any point in the future you wish to globally disable this connector without removing it, you can toggle the Enabled option.

When you are done, click Save connector.

**Troubleshooting**

<figure><img src="../../.gitbook/assets/image (5).png" alt="A popup saying Could not start connection, OAuth is not available for this connector"><figcaption></figcaption></figure>

This popup can indicate two potential conditions:

* Passport keys are invalid on the Pixelfed instance (contact your instance admin)
* You have made a typo
