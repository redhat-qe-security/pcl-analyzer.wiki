# Meeting Minutes

### 2016-06-15
* discussion
  * reading various types of inputs, how to set entropy
  * dynamic computing of entropy added during transformation
  * composing transformation rules (multi-argument transfrom()? NO)
* **AI:**
  * remove .pyc files (.gitignore)
  * rationalize repository structure (get inspired by some advanced Python project, e.g. tlslite-ng
  * get rid of .sh, create such things in test(s)/ dir
  * have a look PEP-8 (coding standard), ideally apply
  * create simple "analytical" test
    * run on some chosen data and check results are as expected
  * have a look at Travis CI
* **AI [sz]:**
  * investigate abstractmethod issue with loadToDict() method (rules.py)


### 2016-06-09
* what's new:
  * big rewrite, implementing abstract classes
* **AI remaining from past:**
  * other abstractions:
    * PasswordObtain - ... -> PassData
* **AI:**
  * Rule -> transform: take only password data
    * different leet tables => different classes
  * Library (class): incorporate delimiter into it, don't specify as argument
  * remember transformations in PassData (PassData -> Rule -> PassData)



### 2016-05-26
* whats new:
  * exam period, not much work for ~2 weeks
  * 1 new commit 
* plan for next 1-2 weeks
  * lot of time
  * lot of work
* **Action items:**
  * loading leet tables - use dict in source
  * abstract classes where possible
    * Rule (transforming password) - PassData -> PassData
    * LibraryCheck - PassData -> CheckResult(isOk, reason)
    * PasswordObtain - ... -> PassData