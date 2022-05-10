Lola can be configured with a settings file:
   - `~/.config/Lola/Lola.ini` for Unix and Mac OS X
   - `%APPDATA%\Lola\Lola.ini` for Windows

## AWS Console Links Configuration

### Use your default browser
```ini
[Console]
DefaultBrowser=true
```

### Custom URL template
We provide the following placeholders to construct an URL: `{{accountId}}`, `{{region}}` and `{{consoleURL}}`
```ini
[Console]
UrlTemplate=https://my.example.com/account/{{accountId}}/console?destination={{consoleURL}}
```
This would open the following URL for i.e. an S3 bucket in your default browser:

`UrlTemplate=https://my.example.com/account/123456789876/console?destination=https://s3.console.aws.amazon.com/s3/buckets/mybucket`
