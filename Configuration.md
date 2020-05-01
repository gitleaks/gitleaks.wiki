<p align="center">
  <img alt="gitleaks" src="https://raw.githubusercontent.com/zricethezav/gifs/master/gitleakslogo.png" height="70" />

### Default Configuration
The default configuration Gitleaks uses is located [here](https://github.com/zricethezav/gitleaks/blob/master/config/default.go). Configuration files contain a few different toml tables which will be explained below.

### Rules
The first and most commonly edited array of tables is `[[rules]]`. This is where you can define your own custom rules for Gitleaks to use while scanning repos. Example keys/values within the `[[rules]]` table:
```
[[rules]]
  description = "description of the rule"
  regex = '''my regex'''
  tags = ["key", "example", "token"]
  whitelist = ['''ignore this regex''', '''and this one''']
```

We can also **combine** regular expressions AND entropy:
```
[[rules]]
  description = "entropy and regex example"
  regex = '''my regex'''
  [[rules.Entropies]]
    Min = "4.3"
    Max = "7.0"
```
Translating this rule to english, this rule is stating: "if I encounter a line of code that matches *regex* AND the line falls within the bounds of a [Shannon entropy](https://en.wikipedia.org/wiki/Entropy_(information_theory)) of 4.3 to 7.0, then the line must be a leak"

Taking this a step further, we can alos combine regular expression **groups** and entropy. First let's take an example line of code that contains a generic secret: `aws_secret_access_key='ABCDEF+c2L7yXeGvUyrPgYsDnWRRC1AYEXAMPLE'`
TODO finish this documentation up