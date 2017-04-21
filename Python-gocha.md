### How to send email through outlook 
```
def sendEmail(bodyHtml):
    outlook = win32.Dispatch('outlook.application')
    mail = outlook.CreateItem(0)
    mail.To = 'gax@microsoft.com'
    mail.Subject = 'Whitelist check'
    mail.Body = 'Message body'
    mail.HTMLBody = bodyHtml# this field is optional
    mail.Send()
```

### How to run python script as a windows service
[example](http://www.chrisumbel.com/article/windows_services_in_python)

### python check url redirection
```
def get_redirected_url(url):
    opener = urllib2.build_opener(urllib2.HTTPRedirectHandler)
    request = opener.open(url)
    return request.url
```

### python requests package
- Easy to use. [Documentation](http://docs.python-requests.org/en/master/)

### exception 
```
try:
    dosomething()
exception:
    eat the exception
```

### `map`,`reduce`,`filter`
- pattern: `map/reduce/filter(f, iterable)`