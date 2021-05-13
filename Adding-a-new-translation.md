## Summary

Please add a pull request to this repository. Following files must be included in the changelist:

- locale/languages.json
- locale/[langcode].csv
- (Optional) locale/[langcode]assetbundle
- LICENSE.Translation.[langname].md
- AUTHORS.Translation.[langname].md

***

### Adding a new language entry (locale/languages.json)

This JSON file lists available languages. Each entry in the root directory represents a language. For example, this part defines Korean language:

```
{
    "Korean": {
        "Texts": "ko.csv",
        "FontAssetBundle": "koassetbundle",
        "FontFallbacks": {
            "Acme-Regular SDF": "DoHyeon-Regular SDF",
            "PTSansNarrowRegular SDF": "GothicA1-Medium SDF",
            "PTSansNarrowBold SDF": "GothicA1-Bold SDF",
            "Roboto-Medium SDF": "NotoSansKR-Regular SDF",
            "Roboto-MediumItalic SDF": "NotoSansKR-Bold SDF",
            "Roboto-Black SDF": "NotoSansKR-Black SDF",
            "Journal SDF": "NanumBrushScript-Regular SDF"
        },
        "OptionalFeatures": "OverrideFontScalingAsFallbackOnes, KoreanWordWrapping"
    },
    // ...
}
```

Following options are supported:
* `Texts`: Filename to the CSV file that contains the text translation.
* `FontAssetBundle`: (Optional) Filename to the Unity asset bundle file that contains the font files. See details in below.
* `FontFallbacks`: (Optional) Mapping of the font to patch and its replacements. Each replacement must be present in the asset bundle file.
* `OptionalFeatures`: (Optional) List of comma-separated features required for the translation. This option is usually implemented as needed on per-language basis.
  * `OverrideFontScalingAsFallbackOnes`: If enabled, apply the font scaling adjustment. See details below.
  * `KoreanWordWrapping`: For Korean language. Apply `<nobr>` wrapping on every single Korean word to properly implement line breaking.

We recommend to use the filename convention in "[langcode].csv" and "[langcode]assetbundle" for consistency.

---

### Text translation (locale/[langcode].csv)

This is a CSV file that contains all strings for a language.

We recommend [Weblate](https://weblate.org/) to create this file. Unfortunately we do not host a centralized crowdsourcing translation site for now - after all, it costs hosting price and maintenance efforts - so our recommendation is to use a [self-hosted Weblate docker instance](https://docs.weblate.org/en/latest/admin/install/docker.html) to start crowdsourcing your translation. Just specifying your forked repository as a Git source should be enough for Weblate to grab the strings and to begin your translation.

The strict requirements for this file is:

* It must use a common CSV dialect, aka Excel variant, which is supported by various CSV libraries.
* It must have a header line.
* It must have a column named "source" that matches to the string key of the game.
* It must have a column named "target" which is a translation.

In addition to this, we recommend to follow these guidelines for the sake of compatibility with Weblate:

* The CSV file should be operated in "quote everything" mode. This mode is also supported by various CSV libraries as well.
* It must have following columns in order: `"location","source","target","ID","fuzzy","context","translator_comments","developer_comments"`. See [Weblate documentation](https://docs.weblate.org/en/latest/formats.html#csv-files).

The `en.csv` file hosted in this repository follows all of the conventions above.

---

### Replacing the fonts (locale/[langcode]assetbundle)

These are only rough steps. It requires Unity to create an AssetBundle file.

1. Find the fonts you want to use as replacements. **The font must be publicly usable by this project.** [Google Fonts](https://fonts.google.com/) is probably one of the easiest way to grab them.
2. Install Unity. For the game build #12731 the recommended version is 2019.4.4 as the game is built around it.
3. Follow the [TextMesh Pro: Font Asset Creation](https://learn.unity.com/tutorial/textmesh-pro-font-asset-creation) tutorial to create SDF fonts from your fonts.
4. Follow the [Introduction to Asset Bundles](https://learn.unity.com/tutorial/introduction-to-asset-bundles) tutorial to create an AssetBundle file that contains your font.
5. Link the fonts properly in `languages.json` file.
6. Run the game and see if your fonts are properly applied for non-English texts. If there are line spacing / glyph size problems, try enable `OverrideFontScalingAsFallbackOnes` feature as a workaround.

Note: The way how font patching works is to dynamically register your fonts as a "fallback fonts" of the base fonts respectively, i.e. as a replacement when a glyph is missing on the base fonts. Unfortunately the text engine used in Monster Train does not align texts well, if there are significant differences between the base font and the fallback one in terms of font face information (e.g., line height, descending line). The `OverrideFontScalingAsFallbackOnes` feature *tries* to bring those information from the fallback font (yours) to the base one (game) so that it aligns well on your font instead of the base ones. Use it only if necessary. In general, if your language barely uses Latin characters then you might want to turn it on. Otherwise you wouldn't want to.

---

### Properly attributing your work (LICENSE.Translation.[langname].md, AUTHORS.Translation.[langname].md)

Please include these files to your commit properly. The licensing text must include not only for your translated texts, but for any other things like fonts.