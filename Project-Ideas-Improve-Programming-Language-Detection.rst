Improve Programming language detection and classification in ScanCode
=====================================================================

ScanCode programming language detection is not as accurate as it could be and
this is important to get this right to drive further automation. We also need to
automatically classify each file in facets when possible. 

The goal of this project is to improve the quality of programming language
detection (which is using only Pygments today and could use another tool, e.g.
some Bayesian classifier like Github linguist, enry ?). And to create and
implement a flexible framework of rules to automate assigning files to facets
which could use some machine learning and classifier.

- **Level**
    - Intermediate to Advanced
- **Tech**
    - Python
- **URLS**
    - https://github.com/nexB/scancode-toolkit/issues/426
    - https://github.com/nexB/scancode-toolkit/issues/1012
    - https://github.com/nexB/scancode-toolkit/issues/1036
- **Mentors** 
    - @pombredanne https://github.com/pombredanne
