The release of v2.0.0 introduced a number of changes including a restructure of the gitleaks config file. I changed the toml table of `[[regexes]]` to `[[rules]]` as the table entries include more than just regex matching now.

### Rule Table Entries
- description -- Description of the rule.
- regex -- Regular expression of a rule. 
- entropies -- Entropy ranges for gitleaks audit. If a line or word (based on entropyROI) falls within any of the ranges supplied, gitleaks will mark this as a leak.
- entropyROI -- This is the entropy region of interest which can either be a line or a word. By default gitleaks will use the entire line for checking entropies. If you specify `entropyROI="word"` gitleaks will check the entropy of each space delimited word of each line.
- filetypes -- Filetypes allows you to match regexes on file paths. 
- tags -- Used for reporting information so you can easily group and filter types of leaks in your reports.
- severity -- Used for reporting information so you can easily group and filter leak serverity in reports.


### Some Examples
#### 1. Generic key
```
title = "generic key"
[[rules]]
description = "This generic key rule will check go, python, and c files for lines that match the regex below AND fall within the entropy ranges"
regex = '''(?i)key(.{0,6})?(:|=|=>|:=)'''
entropies = [
    "4.1-4.3",
    "5.5-6.3",
]
entropyROI = "line"
filetypes = [".go", ".py", ".c"]
tags = ["key"]
severity = "8"
```

#### 2. Entropy ROI word
```
title = "entropy ROI word"
[[rules]]
description = "Checks each word of each line for entropy values between 4.1 and 4.3"
entropies = ["4.1-4.3"]
entropyROI = "word"
tags = ["key"]
severity = "medium"
```

#### 3. PEM Files
```
title = "alerting for pem files"
[[rules]]
description = "Any pem file"
filetypes = [".pem"]
tags = ["mail", "pem"]
severity = "low"
```