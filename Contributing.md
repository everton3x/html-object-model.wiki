# How to contribute

Contributions to the project are always welcome, however, to maintain consistency, please follow these steps:

1. Fork the project;
2. Create a new branch in one of the following formats:

    a. for fixes: *fix/branch_name*

    b. for new features: *feature/branch_name*

    c. for other purposes: *other/branch_name*

3. Write PHPUnit tests, if you add new functionality;
4. After completing your contribution, run the commands:

    a. `composer pretty-code`

    b. `composer check-copypaste`

    c. `composer check-mess-detector`

    d. `composer code-static-analyse`

    e. `composer check-code-standard`

    f. `composer test-code`

5. If you change the code because a command has not passed, repeat all commands until all checks and tests are successfully completed;
6. Make a pull request to the master;
7. Wait for our evaluation, and thank you.

Keep in mind that overridden changes will only be accepted if:
- the Code Quality workflow passes successfully (this will not be a problem if you have successfully executed all the aforementioned commands); and
- the changes are properly documented in the source code;

Also, don't forget to make relevant comments on commits/pull requests.