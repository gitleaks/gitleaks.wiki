<p align="center">
  <img alt="gitleaks" src="https://raw.githubusercontent.com/zricethezav/gifs/master/gitleakslogo.png" height="70" />
</p>
This page will give an overview of how to run a Gitleaks scan on a remote and local repo, and on local uncommitted changes.

#### Basic repo-url scan:
```
gitleaks --repo-url=https://gitlab.com/gitlab-org/security-products/tests/secrets -v
```
This scans the entire history of tests/secrets and logs leaks as they are encountered -v/--verbose being set.

#### Basic repo-url scan output to a report:
```
gitleaks --repo-url=https://gitlab.com/gitlab-org/security-products/tests/secrets -v --report=my-report.json
```
If we want the report in sarif or csv we can set the `-f/--format` option

#### Scan specific commits:
```
gitleaks --repo-url=https://gitlab.com/gitlab-org/security-products/tests/secrets --commits=ef0d61a40bbf6cfd89b2cd7f4ffb431e386c0da9 -v
```

#### Scan local repo:
```
gitleaks --path=path/to/local/repo -v
```

#### Scan repos contain in a parent directory:
If we had `repo1`, `repo2`, `repo3` all under `path/to/local`, gitleaks will discover and scan those repos.
```
gitleaks --path=path/to/local/ -v
```


#### Scan local directory:
You might want to scan the current contents of a repo, ignoring git alltogether. You can use the `--no-git` option to do this.
```
gitleaks --path=path/to/local/repo -v --no-git
```

#### Scan a file:
Or you might want to scan a single file using gitleaks rules. You can do this by specifying the file in `--path` and including the `--no-git` option.
```
gitleaks --path=path/to/local/repo/main.go -v --no-git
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