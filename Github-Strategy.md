## Work Flow
1. Open New Issue
2. Make a new branch 
3. after work is done, do pull request 


<details>
<summary>Git Issue Template</summary>
## Issue making template 

```
## 🤷‍♂️ Description

write a summary of a work


## 📝 Primary Commits

- [x] details of the work
- [ ] details of the work
- ...
```

</details>

## Branch Naming Rule
feature branch must follow [android/be]/feature/#{ISSUE_NUMBER}-FEATURE_NAME
Ex) [android/be]/feature/#1-spring_initializr

- prefix : as similar as commit message. 

Ex : `android/feature/86-card_add_in_history`

## Commit Convention
commit message may follow next example

Ex : `feat: spring initializr added`

** Several commit types

- feat (new feature for the user, not a new feature for build script)
- fix (bug fix for the user, not a fix to a build script)
- docs (changes to the documentation)
- style (formatting, missing semi colons, etc; no production code change)
- refactor (refactoring production code, eg. renaming a variable)
- test (adding missing tests, refactoring tests; no production code change)
- chore (fix typo; updating grunt tasks etc; no production code change)
- build (Commits to build-related files)
