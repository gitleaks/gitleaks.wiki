<p align="center">
  <img alt="gitleaks" src="https://raw.githubusercontent.com/zricethezav/gifs/master/gitleakslogo.png" height="70" />

### Default Configuration
The default configuration Gitleaks uses is located [here](https://github.com/zricethezav/gitleaks/blob/master/config/default.go). Configuration files contain a few different toml tables which will be explained below.

### Rules
The first and most commonly edited array of tables is `[[rules]]`. This is where you can define your own custom rules for Gitleaks to use while scanning repos. Example keys/values within the `[[rules]]` table:
```
[[rules]]
  description = "description of the rule"
  regex = '''secret(.{0,20})['|"]([0-9a-zA-Z-._{}$\/\+=]{20,120})['|"]'''
  tags = ["key", "example", "token"]
  whitelist = ['''ignore this regex''', '''and this one''']
```

We can also **combine** regular expressions AND entropy:
```
[[rules]]
  description = "entropy and regex example"
  regex = '''secret(.{0,20})['|"]([0-9a-zA-Z-._{}$\/\+=]{20,120})['|"]'''
  [[rules.Entropies]]
	Min = "4.5"
        Max = "4.7"
```
Translating this rule to english, this rule is stating: "if I encounter a line of code that matches *regex* AND the line falls within the bounds of a [Shannon entropy](https://en.wikipedia.org/wiki/Entropy_(information_theory)) of 4.3 to 7.0, then the line must be a leak"

Taking this a step further, we can combine regular expression **groups** and entropy. First let's take the example this example: `aws_secret_access_key='ABCDEF+c2L7yXeGvUyrPgYsDnWRRC1AYEXAMPLE'`. There are two parts of this line that are of interest to us:
1. `aws_secret_access_key` - This is the assumed variable that is being assigned a hardcoded secret. This will be capture by the `secret(.{0,20})` part of the regex. 
2. `'ABCDEF+c2L7yXeGvUyrPgYsDnWRRC1AYEXAMPLE'` - The hardcoded key. This would be captured by `['|"]([0-9a-zA-Z-._{}$\/\+=]{20,120})['|"]`


TODO finish this documentation up