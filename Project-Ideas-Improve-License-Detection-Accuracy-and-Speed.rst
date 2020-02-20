Improve License detection accuracy and speed in ScanCode
========================================================

ScanCode license detection is using a sophisticated set of techniques
base on automatons, inverted indexes and sequence matching. There are some cases
where license detection accuracy could be improved (such as when scanning long
notices). Other improvements would be welcomed to ensure the proper detected
license text is collected in an improved way. Dealing with large files sometimes
trigger a timeout and handling these cases would be needed too (by breaking files
in chunks). The detection speed could also be improved possibly by porting
some critical code sections to C or Rust and that would need extensive profiling. 

- **Level**
    - Advanced
- **Tech**
    - Python, C/C++, Rust, Go
- **Mentors** 
    - @mjherzog https://github.com/mjherzog 
    - @pombredanne https://github.com/pombredanne
