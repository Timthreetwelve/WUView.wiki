### Current Languages
|Language|Code|Version Added|
|:-------|:--:|:-----------:|
|English|en-US|n/a|
|English|en-GB|0.5.21|
|Spanish|es-ES|0.5.21|
|Dutch|nl-NL|0.5.22|
|Italian|it-IT|0.5.22|
|Catalan|ca-ES|0.5.23|
|French|fr-FR|0.5.23|
|German|de-DE|0.5.23|
|Polish|pl-PL|0.5.24|
|Slovak|sk-SK|0.5.25|
|_Your Language_|?|?|
***

### How to contribute
If you would like to contribute to the WUView translation effort your help would certainly be appreciated. 👏 

This is my first attempt at making an app multilingual, so it may take me a few iterations to get things right.

If you have a question or feedback to share, I've enabled [Discussions](https://github.com/Timthreetwelve/WUView/discussions) for this repository. 

***

### Pull Requests
PRs are welcome for adding a new language or for making updates to an existing one. Now that I'm more comfortable working with PRs, they are the preferred way to add or update a language. However, if you aren't comfortable with using a pull request, I'm happy to work with you to find a way that we are both comfortable with.

***

### Do's and Don'ts
- **Do** use the [Languages/Strings.en-US.xaml](https://github.com/Timthreetwelve/WUView/blob/main/WUView/Languages/Strings.en-US.xaml) file as a starting point. This file will be up to date with the latest changes. Look to the upper right, there is a button labeled `Raw`. Immediately to the right  there are buttons to copy or download the file. 

- **Do** update the strings between the tags. For example, in the following, _Version_ would be updated to the appropriate word or phrase.
``` XML
<sys:String x:Key="About_Version">Version</sys:String>
```

- **Don't** change the opening or closing tags. 
``` XML
<sys:String x:Key="About_Example"> and </sys:String>
```

- **Don't** change the value of the key. 
``` C
x:Key="About_Example"
```

- Please don't sort, minify, or prettify the file or change the layout in any way.

***

### File layout
The file is arranged in sections. Strings are grouped together based on how or where in the application they are used. The key will provide a hint as to how the word or phrase is used.

***

### Interpolated strings
When you see a digit in curly braces, (e.g., `{0}`), that string will be interpolated at runtime, replacing the `{0}` with an appropriate value. The value can be a string or a number. For example, "Displaying `{0}` of `{1}` updates" might be displayed as "Displaying 23 of 142 updates". In addition to checking the translation, also check that the placement of the `{0}` makes sense in the translated language.

***

### Editor
If you use an editor that can display the file in XML format, such as **Notepad++**, **Visual Studio** or **VS Code**, it will be easier to visualize the file and see what needs to be updated.

***

### Provide the Language Name
- Specify the name of the language, as it should appear in the language drop-down on the settings page. This should be the **local spelling** of the language name.
- The language name in English.
- The language code. For example, `(en-US)` 

Put this information after ` Language name here: ` in the comments section at the top of the language file.

***

### Acknowledgement
If you wish to be acknowledged, specify your GitHub user ID, or another way you wish to be identified. The acknowledgement will appear on the About page.

***

### File Name
When translation is complete, save the file as `Strings.xx-XX.xaml` where _xx-XX_ is the language code. Until a better method comes along, open a new [Translation Issue](https://github.com/Timthreetwelve/WUView/issues/new/choose), fill out the form and attach the file. Or, open a pull request if you are comfortable with that method.

<BR/>

### Thank You! :heart: