High volume matching automatons and data structures
===================================================

Finding similar code is a way to detect the origin of code against an index of
open source code.

To enable this, we need to research and create efficient and compact data
structures that are specialized for the type of data we lookup. Given the volume
to consider (typically multi billion values indexed) there are special
considerations to have compact and memory efficient dedicated structures (rather
than using a general purpose DB or Key/value pair store) that includes looking
at automata, and memory mapping. This types of data structures should be
implemented in Rust as a preference (though C/C++ is OK) and include Python
bindings.

There are several areas to research and prototype such as:

- A data structure to match efficiently a batch of fix-width checksums (e.g.
SHA1) against a large index of such checksums, where each checksum points to
one or more files or packages. A possible direction is to use finite state
transducers, specialized B-tree indexes, blomm-like filters. Since when a
codebase is being matched there can be millions of lookups to do, the batch
matching is preferred.

- A data structure to match efficiently a batch of fix-width byte strings (e.g.
LSH) against a large index of such LSH within a fixed hamming distance, where
each points to one or more files or packages. A possible direction is to use
finite state transducers (possibly weighted), specialized B-tree indexes or
multiple hash-like on-disk tables.

- A memory-mapped Aho-Corasick automaton to build large batch tree matchers.
Available Aho-Corasick automatons may not have a Python binding or may not allow
memory-mapping (like pyahocorasick we use in ScanCode). The volume of files we
want to handle requires to reuse, extend or create specialized tree/paths
matching automatons that can handle eventually billions of nodes and are larger
than the available memory. A possible direction is to use finite state
transducers (possibly weighted).

- Feature hashing research: we deal with many "features" and hashing to limit
the number and size of the each features seems to be a valuable thing. The goal
is to research the validaty of feature hashing with short hashes (15, 16 and
32 bits) and evaluate if this leads to acceptable false-positive and loss of
accuracy in the context of the data structures mentioned above.
 
Then using these data structures, the project should create a system for
matching code as a Python-based server exposing a simple API.
This is a green field project.


- **Level**
    - Advanced
- **Tech**
    - Rust, Python
- **URLS**
    - https://github.com/nexB/scancode-toolkit-contrib for samecode fingerprints drafts.
    - https://github.com/nexB/scancode-toolkit for commoncode hashes
- **Mentors**
    - @pombredanne https://github.com/pombredanne
