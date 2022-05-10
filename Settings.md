## AWS console Links Configuration
You can change the default behavior in the Lola settings file:
   - `~/.config/Lola/Lola.ini` for Unix and Mac OS X
   - `%APPDATA%\Lola\Lola.ini` for Windows

### Use your default browser
```ini
[Console]
DefaultBrowser=true
```

### Custom URL template
We provide the following placeholders to construct an URL: `{{accountId}}`, `{{region}}` and `{{consoleURL}}`
```ini
[Console]
UrlTemplate=https://my.example.com/account/{{accountId}}/{{region}}/console?destination={{consoleURL}}
```
