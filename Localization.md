##Cauldron.Core
The convertion extensions (ToDouble, ToFloat, ToInteger, ...) are converted using the _CurrentCulture_ in .NET Desktop _Windows.System.UserProfile.GlobalizationPreferences.Languages[0]_ in UWP by default. There are also a built-in en-US formatted versions of the convertion extensions (ToDoubleUS, ToFloatUS, ...).
##Cauldron.XAML
Cauldron XAML uses Cauldron.Localization to localize some of the most common words (e.g. OK, Cancel, Copy, Close...) used in GUIs. These word are translated in german, english, chinese, greek, japanese, korean, lituanian, portuguese, russian, spanish, swedish, thai and french. Feel free to add new languages or to correct existing ones.
##Cauldron.Localization
The Locale class is a singleton dictionary that can be loaded with different translations from various sources. The source itself is required to implement the _ILocalizationSource_ interface. The Local class is also capable of converting numeric values to a readable string representation.<br/>long, int, ulong and uint are formatted using {0:#,#} format string. <br/>double, float and decimal are formatted using {0:#,#.00} format string. <br/>Enums are formatted to $"{value} - {name}".<br/>
_Locale_ adds a * to the end of the string if it was unable to find the key in any of the sources.
<br/>See [Locale.Item](https://reflection-emit.github.io/Cauldron/desktop/html/P_Cauldron_Localization_Locale_Item.htm).
####Example of a source implementation for a YAML source:
```cs
    [Component(typeof(ILocalizationSource), FactoryCreationPolicy.Singleton)]
    public sealed class LocalizationSource : ILocalizationSource
    {
        private Dictionary<string, PropertyInfo> language = new Dictionary<string, PropertyInfo>();
        private Dictionary<string, LocalizationKeyValue> localizations = new Dictionary<string, LocalizationKeyValue>();

        [ComponentConstructor]
        private LocalizationSource()
        {
            foreach (var item in YamlConvert.DeserializeObject<LocalizationKeyValue>(Assemblies.GetManifestResource("strings.yaml").TryEncode()))
                this.localizations.Add(item.Key, item);

            foreach (var item in typeof(LocalizationKeyValue).GetProperties(BindingFlags.Instance | BindingFlags.Public))
                this.language.Add(item.GetCustomAttribute<YamlPropertyAttribute>().Name, item);
        }

        public bool Contains(string key, string twoLetterISOLanguageName) => this.localizations.ContainsKey(key);

        public string GetValue(string key, string twoLetterISOLanguageName)
        {
            var lang = this.localizations[key];

            if (this.language.ContainsKey(twoLetterISOLanguageName.ToLower()))
            {
                var result = this.language[twoLetterISOLanguageName].GetValue(lang) as string;
                if (string.IsNullOrEmpty(result))
                    return lang.English;

                return result;
            }
            else
                return lang.English;
        }

        private class LocalizationKeyValue
        {
            [YamlProperty("zh")]
            public string Chinese { get; set; }

            [YamlProperty("en")]
            public string English { get; set; }

            [YamlProperty("fr")]
            public string French { get; set; }
             
            ...

            [YamlProperty("th")]
            public string Thai { get; set; }

            [YamlProperty("key")]
            public string Key { get; set; }
        }
    }
```