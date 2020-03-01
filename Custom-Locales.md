LWC Trust includes locales for a couple languages by default, however if you want more control over the messages, you can write a custom file quite easily. Here is how you do it:

1) Create a file in the LWC Trust folder named `locale_<name>.properties`, where `<name>` is the name of your new locale.
2) Add the messages that you would like to change. The [default locale](https://github.com/pop4959/LWCTrust/blob/master/src/main/resources/locale_en.properties) may be a useful reference to get started.
3) Change the `locale` setting in config.yml to your locale `<name>`.
4) Restart the server if you haven't already, for your changes to take effect.

Note: Please consider making a [pull request](https://github.com/pop4959/LWCTrust/pulls) if you are improving an existing locale, or if your language is currently not supported.