# Templates and tag presets

If you find yourself writing the same things over and over, we have a few ways to save you some time.

**Templates**

A template is a reusable body for your posts, written in Markdown.

1. Click Templates on the left, then New template
2. Enter a title, and write your template
3. Click Save template

<figure><img src="../.gitbook/assets/new-template.png" alt="The New template window, with the Title and Markdown body boxes and a preview"><figcaption></figcaption></figure>

When you create a post, select it under Template. The template is used in place of your Description, so put `{description}` into it where you want that to appear. `{title}` will add your title.

You can also add your own variables; put the name in curly brackets, such as `{link}`, then add the key (link) and value under Variables when you create your post. If you don't give it a value, it will be blank.

If you only want something to appear when a variable has a value, you can do this:

```
{if link}Have a look here: {link}{else}Link coming soon!{/if}
```

**Text templates**

A text template is a snippet of text which can be different for each Connector; for example, you can tag someone by their handle on Bluesky, and use their name everywhere else.

1. Click Text templates on the left, then New text template
2. Enter a name; this can only have letters, digits, underscores and hyphens
3. Enter a default value
4. Enter a different value for any Connectors that need it
5. Click Save text template

<figure><img src="../.gitbook/assets/new-text-template.png" alt="The New text template window, with the Name and Default value boxes and a box for each connector"><figcaption></figcaption></figure>

To use it, click "Insert text template" when you create a post, or put the name into your post like this:

```
{{tt:mention}}
```

{% hint style="warning" %}
Text templates are filled in when your post is sent, so if you change or delete one, it will affect any posts you have scheduled.
{% endhint %}

**Tag presets**

A tag preset is a saved set of tags.

1. Click Tag presets on the left, then New preset
2. Enter a name, and your tags separated by commas
3. Click Save preset

<figure><img src="../.gitbook/assets/new-tag-preset.png" alt="The New tag preset window, with the Name and Tags boxes"><figcaption></figcaption></figure>

When you create a post, click Presets above your tags to choose one. You can replace your tags with the preset, or add them to the ones you already have.

You can also save the tags you have entered as a new preset from here, or update one you already have.
