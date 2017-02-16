# Project structure

- `benchmark`: contains source code for benchmarks of separate components. We use [google benchmark](https://github.com/google/benchmark).
- `circle.yml`: config file for [circleci](https://circleci.com) -- our continuos integration service
- `CMakeLists.txt`: main cmake file, which contains build options, target for libametsuchi
- `CPPLINT.cfg`: config file for [cpplint](https://github.com/google/styleguide/tree/gh-pages/cpplint) -- a tool, which helps to preserve [google codestyle](https://google.github.io/styleguide/cppguide.html)
- `dependencies.cmake`: 
- `docs`: root directory for documentation
- `external`: directory, which contains include and build files for external projects (gtest, keccak, etc...)
- `functions.cmake`: in this file we store all cmake functions created by us, just for convenience
- `include`: root folder for header files. Contains folder `ametsuchi`, so all includes are namespaced:
  
  `#include <ametsuchi/some_header.h>`

- `src`: root foolder for source files. **Must** copy the structure of `include` folder:

  ```
  include/ametsuchi/pager/manager.h
  src/ametsuchi/pager/manager.cc
  ```

- `test`: root folder for test files. **Must** copy the structure of `include` folder:

  ```
  include/ametsuchi/pager/manager.h
  test/ametsuchi/pager/manager_test.cc
  ```

  We use [gtest](https://github.com/google/googletest).

- `schema`: folder for [flatbuffers schema](https://github.com/google/flatbuffers/)
  
- `README.md`
- `CONTRIBUTING.md`
- `LICENSE`