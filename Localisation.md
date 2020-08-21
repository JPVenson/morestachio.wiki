Morestachio has an Optional module that provides an way to access Translations for your template called `MorestachioLocalizationService`.   

Morestachio translations contain 4 mayor parts:
- An instance of `IMorestachioLocalizationService`
- An Formatter to access an Translation over the formatter syntax `LocalizationFormatter`
- The `MorestachioLocalizationTagProvider` to provide translations with the {{#Loc ""|Expression}}
- An `MorestachioCustomCultureLocalizationBlockProvider` block that allows you to change the Culture midtemplate 

To use the build-in module you have to call the `RegisterLocalizationService` extension method on an `ParserOptions` object. This will register all nesseary parts. The Method has an parameter where you should setup an instance of `IMorestachioLocalizationService`.

The default Implementation of `IMorestachioLocalizationService` is called `MorestachioLocalizationService` and must be initialized with one or more `ITranslationResource` by calling the `MorestachioLocalizationService.Load` method. It also provides an optional argument `transformReferences` that will search in all translation entries and replaces all parts like this `{Other.Key.To.Translation}` with the given translation from the same culture.
Example:
| Key | DE-DE | EN-US | Result-DE | Result-US
|---|---|---|---|---|
| KeyA | Hallo | Hello | Hallo | Hello |
| KeyB | Welt | World | Welt | World |
| KeyC | {KeyA} - {KeyB} | {KeyA} - {KeyB} | Hallo - Welt | Hello - World

To get an Translation in your Template you can ether use an string from your data and invoke the `Loc("KeyA")` formatter on it (ether the global or the SourceObject aware one) or you use the `{{#Loc "KeyA"}}` tag for it. Both the Formatter and the Tag will use the set `ParserOptions.CultureInfo` to the the translation. If you want to use a different Culture within a certian region in the template, you can use the `{{#LocCulture "DE-DE"}} ... {{/LocCulture}}` block to change the culture