You can get notified when miners are offline/recovered. To do so you need to configure a SMTP server and receiving mail address in the config.

For eg. gmail the config would look like this:
```
mail:
  host: 'smtp.googlemail.com'
  port: 465
  secure: true,
  user: 'yourmail@gmail.com'
  pass: 'yourpassword'
  mailTo: 'your.receiving.mail@domain.tld'
```

Also you need to enable "less secure apps" when using gmail to send mails: https://support.google.com/accounts/answer/6010255