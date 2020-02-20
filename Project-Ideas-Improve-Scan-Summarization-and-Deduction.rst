Improve ScanCode scan summarization and deduction
=================================================

The goal of this project is to take existing scan results and infer
summaries and perform some deduction of license and origin at a higher level,
such as the licensing or origin of a whole directory tree. The ultimate goal is
to automate the conclusion of a license and origin based on scans.
This could include using statistics and machine learning techniques such as
classifiers where relevant and efficient. 

This should be implemented as a set of ScanCode plugins and further the
summarycode module plugins.

- **Level**
    - Advanced
- **Tech**
    - Python (Rust and Go welcomed too)
- **URLS**
    - https://github.com/nexB/scancode-toolkit/issues/426
    - https://github.com/nexB/scancode-toolkit/issues/377
- **Mentors** 
    - @pombredanne https://github.com/pombredanne
    - @JonoYang https://github.com/JonoYang
