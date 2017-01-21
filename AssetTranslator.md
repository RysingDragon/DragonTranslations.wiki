This is a guide for using the AssetTranslator. The AssetTranslator as the name might suggest, uses Assets. If you don't know what an Asset is, I suggest you read the sponge docs on them [here](https://docs.spongepowered.org/master/en/plugin/assets.html)

To get started with using the AssetTranslator you're going to need to create an instance of it, inputting the default locale for the translator like so:
```java
AssetTranslator assetTranslator = new AssetTranslator(Locales.EN_US);
```
The default locale is what Translator#translate(Locale locale, String key) will fall back to if a Locale is entered but can not find the translation for that locale.

The AssetTranslator uses Assets of <code>.lang</code> files. You might be familar with this if you've worked with Minecraft Forge translations before. If not, I'll show a few examples below:

**en_US.lang**

```
player.command.success=The command was executed successfully.
player.command.fail=Something went wrong in the execution of the command.
```
<code>player.command.success</code> is the key which you'll use on all language assets to get the translation.

<code>The command was executed successfully.</code> is the text value for a specific language.
It also supports formatting codes
```
player.command.success=&aThe command was executed successfully.
player.command.fail=&4Something went wrong in the execution of the command.
```
Once you have your asset file filled out, you need to add it to the AssetTranslator.
```java
assetTranslator.addTranslation(locale, asset);
```
That's all there is to using the AssetTranslator