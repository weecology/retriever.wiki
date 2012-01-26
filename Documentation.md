## Testing
Follow these instructions to run a complete set of test imports for any branch

1. Clone the branch you want to test
2. Run {python setup.py install}
3. Run {python tests.py}
4. At the prompt enter the login or filename information for each database engine you want to test
    - SQLite allows relative paths and the file does not have to exist (the Retriever will create it)
    - MS Access requires an absolute path to an already created Access file
    - Ctrl+C will skip any engines you don't want to test
5. When the tests have finished running a table of errors will be returned