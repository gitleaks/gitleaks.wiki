<p align="center">
  <img alt="gitleaks" src="https://raw.githubusercontent.com/zricethezav/gifs/master/gitleakslogo.png" height="70" />
</p>

#### Be sure to check the [issues](https://github.com/zricethezav/gitleaks/issues) tab for your question

#### Question: 
GitLeaks (totalPatchTime) has dramatically different performance on two nearly-identical repos
#### Answer: 
https://github.com/zricethezav/gitleaks/issues/384 thank you @ed-sulli for investigating this


#### Question:
Gitleaks `--branch` option is giving incorrect results
#### Answer:
Don't use `--branch`. Calculate the range of commits within the branch. Example how to do that: https://github.com/zricethezav/gitleaks-action/blob/master/entrypoint.sh#L20-L22. Related issue: https://github.com/zricethezav/gitleaks/issues/407