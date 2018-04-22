
## Using mitmproxy to generate a splatnet2 cookie

1. Download and Setup mitmproxy by following this guide [here](https://docs.mitmproxy.org/stable/overview-installation/). Downloads are [here](https://github.com/mitmproxy/mitmproxy/releases).

2. Start up mitmweb by opening the downloaded file or run `./mitmweb` from your terminal.

3. Find your computer's internal IP:

>**Windows:** Open CMD -> run `ipconfig` -> look for "IPv4 Address:" and save the following text.

>**Mac** System Prefrences -> Networking -> Select the one on top/connected and look for "has the IP Address:" and save the following text.

4. Connect to the proxy on your Android/iOS Device

>**Android** Settings -> Wifi -> tap-hold the network you're connected to -> Modify/Change Settings -> Change Proxy to "Manual" -> Proxy Hostname is your IP Address from step 3 and the port is `8080`

>**iOS** Something similiar, don't have an iOS device to check.

5. Go to [http://mitm.it/](http://mitm.it/) on your Android/iOS device and install the certificate.

6. Open the Nintendo Switch App and log-in if you haven't already, then open the Splatoon 2 "Game Service".

7. Swap back to the mitmweb tab from before and search for a line with `https://app.splatoon2.nintendo.net`, in the request tab look for your cookie `iksm_session = xxxxxx` (xxxxx is your cookie) and put this into a config.yaml at the base directory of this repo in the following format.

```
---
:splat2cookie: xxxxxx
```

8. Close the mitmweb tab and follow step 4 to change your proxy back to "none".

### Guide from [splatnet2statink's Wiki page](https://github.com/frozenpandaman/splatnet2statink/wiki/mitmproxy-instructions)