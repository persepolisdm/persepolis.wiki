## FireFox and LibreWolf
Update persepolis to the latest version(at least version 3.0.0).
LibreWolf is a custom and independent version of Firefox.So the steps are similar.
Install [Persepolis extension](https://addons.mozilla.org/en-US/firefox/addon/persepolis-dlm-integration/) on FireFox or LibreWolf browser.
restart persepolis and your browser.

## Only needed for LibreWolf
For the plugin to work on LibreWolf, some additional steps is required. You must create two symlinks. Checkout this [link](https://librewolf.net/docs/faq/#how-do-i-get-native-messaging-to-work) for more information.
```

ln -s ~/.mozilla/native-messaging-hosts ~/.librewolf/native-messaging-hosts

sudo ln -s /usr/lib/mozilla/native-messaging-hosts /usr/lib/librewolf/native-messaging-hosts

```