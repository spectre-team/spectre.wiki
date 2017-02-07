(work in progress)
# Motivation
The role of C++ language in this project is to provide solutions to algorithmical problems requiring high computational performance. The scope of such algorithms covers all the backend responsible for direct, performance-critical processing of data gathered from higher layers of abstractions, including inter-language operability. Proper operation of this code is of critical importance as ensuring correct algorithms outputs is of highest priority.

The main target for testing is:
* the code performing calculations themselves, as there is no room for code performing faulty calculations, and degradation of functionality after consecutive iterations of such code is inadmissible. **Testing of such code should be done in detail and in restrictive manner.**
* code providing interface for communication with other modules of the application, including code responsible for sending/receiving data of various type (unprocessed, preprocessed, etc.)

# Frameworks
These are two most sensible framework, I need to verify additional things like support for multithreading etc.
## Google Test
https://github.com/google/googletest
## Boost Test
http://www.boost.org/doc/libs/1_63_0/libs/test/doc/html/index.html

