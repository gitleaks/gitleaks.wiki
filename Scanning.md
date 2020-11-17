<p align="center">
  <img alt="gitleaks" src="https://raw.githubusercontent.com/zricethezav/gifs/master/gitleakslogo.png" height="70" />
</p>
This page will give an overview of how to run a Gitleaks scan on a remote and local repo, and on local uncommitted changes.

## Remote Repo Scan
You can run a scan on a remote repo with just one option, `--repo=`
```
gitleaks --repo=https://github.com/gitleakstest/gronit
```
This will yield the output:
```
INFO[2020-04-28T12:53:56-04:00] cloning... https://github.com/gitleakstest/gronit.git
WARN[2020-04-28T12:53:57-04:00] 6 leaks detected. 33 commits audited in 75 milliseconds 466 microseconds
```
#### More Details
We see that 6 leaks have been detected but no additional information is given. To see the output of the actual leak you can use the `--verbose` option which will output information about the leak in json format. Combine `--verbose` with `--pretty` for a nicer looking output.

```
➜  ~  gitleaks --repo=gitleaks --repo=https://github.com/gitleakstest/gronit.git --verbose --pretty
INFO[2020-04-28T13:00:34-04:00] cloning... https://github.com/gitleakstest/gronit.git
Enumerating objects: 135, done.
Total 135 (delta 0), reused 0 (delta 0), pack-reused 135
{
        "line": "const AWS_KEY = \"AKIALALEMEL33243OLIAE\"",
        "offender": "AKIALALEMEL33243OLIA",
        "commit": "eaeffdc65b4c73ccb67e75d96bd8743be2c85973",
        "repo": "gronit.git",
        "rule": "AWS Manager ID",
        "commitMessage": "remove fake key",
        "author": "Zachary Rice",
        "email": "zricethezav@users.noreply.github.com",
        "file": "main.go",
        "date": "2018-02-04T19:43:28-06:00",
        "tags": "key, AWS"
}
...
...
WARN[2020-04-28T13:00:35-04:00] 6 leaks detected. 33 commits audited in 77 milliseconds 738 microseconds

```

## Local Repo Scan
Say you have a large repo that is cloned and available locally. Rather than having Gitleaks clone the repo which could take a significant amount of time, you want to scan the repo locally. This can be done with the `--repo-path` and `--owner-path` options. 
```
gitleaks --repo-path=<path to repo>
```
or using `--owner-path` to scan multiple git repos within a directory
```
gitleaks --owner-path=<path to dir containing git repos>
```

## Uncommitted Changes Scan
In accordance with shifting security left, gitleaks supports scanning on uncommitted changes. Combining Gitleaks with a pre-commit-hook prevents developers from committing secrets. This section will go through setting that up (don't worry git hooks are real simple!).
| `pre commit scan` |
|---|
|  <p align="left"><img src="https://raw.githubusercontent.com/zricethezav/gifs/master/pre-commit-1.gif"></p> |

To add a pre-commit-hook you should add the following to `<repo>/.git/hooks/pre-commit`: 
```
#!/bin/sh
# This is an example of what adding gitleaks to a pre-commit hook would look like.

gitleaksEnabled=$(git config --bool hooks.gitleaks)
cmd="gitleaks --verbose --redact --pretty"
if [ "$gitleaksEnabled" = "true" ]; then
    $cmd
    if [ $? -eq 1 ]; then
cat <<\EOF
Error: gitleaks has detected sensitive information in your changes.
If you know what you are doing you can disable this check using:
    git config hooks.gitleaks false
EOF
exit 1
    fi
fi
```

and voilà, your uncomitted changes are now protected by gitleaks! 