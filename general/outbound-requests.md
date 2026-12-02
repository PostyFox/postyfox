# Outbound Requests

Outbound requests from our platform that we host (generally regarded as "bot" traffic), has a specific pattern; it comes from a specific set of IP Addresses (which we provide to folk like FurAffinity and Cloudflare for the purposes of whitelisting), but we also use a number of User Agents as well.

The combination of these two things are enough for websites to identify us (fingerprint) to know with confidence that it is us - and therefore, trust our traffic, without putting their websites at risk.

Our current default user agent is:

```
Mozilla/5.0 (compatible; PostyFox/1.0; +http://docs.postyfox.com)
```

For the websites which you connect through [PostyFox Connect](../getting-setup/adding-connectors/postyfox-connect.md), we may instead use the user agent of the browser you connected with. This is set for each website by the administrator of the instance.
