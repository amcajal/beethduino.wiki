**Beethduino** project includes a set of test that aim to achieve a 100% [code coverage](#code-coverage).
Each test contains comments to serve as documentation (what the test is suppose to do, how it do it, pre-conditions and post-conditions). So the very code can be used as reference.

## HOW TO EXECUTE TESTS
To perform **Beethduino** testing:
- Build the prototype.
- Connect the board to the computer.
- Add the [*Beethduino Library*](#beethduino-custom-library) to the Arduino IDE. Otherwise, several test will not compile.
- Ensure the Serial Port window is visible (tests prints messages here; check [assertions section](#assertions))
- Upload the desire test to the board (check [types of test](#types-of-test))
- Test will run automatically, unless user interaction is required to generate outputs.

In the Serial Port Window of the Arduino IDE, test results will appear: 
- When running successfully, the test will end normally (top image)
- When failing, a "TEST FAILED" message will appear, containing a full trace to the error -file, method, line, and assertion that failed (bottom image).

![success_test](https://github.com/amcajal/beethduino/blob/master/Software/5_Support/example_test_success.png)
![fail_test](https://github.com/amcajal/beethduino/blob/master/Software/5_Support/example_test_fail.png)

### TYPES OF TEST
**Beethduino** tests are divided in the following sections:
- Component Testing.
- Unit Testing.
- Integration Testing.
- Acceptance Testing.

#### COMPONENT TEST
Component testing checks the physical level of **Beethduino**. Test in this section aims to ensure that the electronic components works as intended:
- *buzzer_component_test.c* checks that the Buzzer generates sound.
- *buttons_component_test.c* checks that the Buttons detect pulsations.
- *lcd_component_test.c* checks that the LCD print text.

By extension, checking the previous components ensures the correct state of the rest of elements (wires, board -clock, memory, pins).

NOTE: *buttons_component_test.c* is the only component test that requires user interaction (each button of the prototype shall be pressed to ensure it works).

#### UNIT TESTING
Unit testing checks the functionality of each single function (module or "unit") in the **Beethduino** code. For example, the *beethduino_unit_test_update_bpm.c* checks that the function *update_bpm* works as defined by the requirements.
Test are established following both the [UML Activity Diagrams](https://github.com/amcajal/beethduino/tree/master/Software/2_Design/Beethduino_Function_UML_XML) (one for each function) and the [Design by Contract](https://en.wikipedia.org/wiki/Design_by_contract) approach. In each test:
- A set of pre-conditions defining a "valid state" are established. System shall be always in this "state" BEFORE executing the function.
- Possible exceptions and its handling procedures are listed.
- A set of post-conditions defining a "valid state" are established. System shall be always in this "sate" AFTER executing the function.
- A preliminary analysis about the expected outcome is included. This can help to define the execution conditions of the test, an even discover flats in the code or design.

The function, using the above as reference, is executed under several conditions, covering all possible situations** and checking that in all of them, the pre-conditions and post-conditions are met.
Usually, each execution condition test a specific requirement (for example, "check that the Beats Per Minute value can not be bigger than 300").
The complexity of the test cases vary, some of them being highly strict. This is due to the "risk assessment": certain functions are more critical, and thus, they shall be tested more exhaustively. The criticality level is
represented in the [Call-graph of Beethduino] (https://github.com/amcajal/beethduino/blob/master/Software/4_Tests/Beethduino_call_graph_and_test_priority.xml) (can be open with [draw.io](https://www.draw.io/) online tool)
In some test, pre-conditions are violated to check the correct functionality of the code even under "impossible" circumstances, and to simplify the code of the test.

Because unit test are very similar, a template is included to allow the creation of new ones, following the already established structure.

NOTE: *Covering all possible situations* shall not be understood literally. For example, when checking ranges of values, unless the range is very small not all possibilities are checked. Instead
the most significant are put under test. Usually, the most significant are the upper bound, the lower bound, and a nominal value between them.

#### INTEGRATION TESTING
Integration testing checks software section as a whole: all functions integrated and able to communicate between them, allowing the full data flow of the system (from the *main* function to the most low level call).
To ensure that, the [Call-graph](https://github.com/amcajal/beethduino/blob/master/Software/4_Tests/Beethduino_call_graph_and_test_priority.xml) of **Beethduino** is used to define the tests: all possible execution branches are tested (all possible function calls). 
This ensures that **Beethduino** code is integrated correctly, and able to perform all required operations specified in the High Level Requirements.
Due to the number of execution conditions to be checked, and the size of the code required to do that -bigger than the memory available in the board-, the test are divided in 2 parts:
- beethduino_integration_test_part1.c
- beethduino_integration_test_part2.c
Integration tests follow a Design by Contract approach too, similar to the Unit Tests, and uses the *Beethduino Library* (#beethduino-custom-library) in order to simulate the full software system and communicate with it (i.e: reproducing button pulsations). 

#### ACCEPTANCE TESTING
Acceptance Tests does not exist as code, but as textual requirements. [User Requirements](@https://github.com/amcajal/beethduino/tree/master/Software/1_Requirements) establish the functionality of **Beethduino* (i.e: "The buzzer shall be muted when MUTE button is pressed AND buzzer is not muted").
These requirements can be used as the acceptance tests: once the prototype is built, the user can interact with it and verify that the requirements are fulfilled, that is, the requirements describe the real behaviour of the metronome. 


### ASSERTIONS
Tests use [assertions](http://ptolemy.eecs.berkeley.edu/~johnr/tutorials/assertions.html). An assertion specifies that a program satisfies certain conditions at particular points in its execution.
In C, assertions are implemented with the *standard assert macro*. The argument to assert must be true when the macro is executed, otherwise the program aborts and prints an error message (as shown before).
Basically, assertions works like "<variable> <comparison> <value>".
For example, if a counter shall be 10 AFTER a loop, an assertion can be set to check: *assert (counter == 10);*
This simple mechanism allows to apply the Design By Contract approach: assertions are used to check the pre-condition and post-conditions of the operation under test. Following the previous example,
assertions can be set to check that a counter's initial value is zero, and that after a certain loop that increases its value, it shall be different from zero.
Assertions, when failing, can retrieve useful information to debug the error: line where error is raised, file that fails, etc. This information can be either print in the screen (using the Serial Port of Arduino),
or saved in a log. This last option opens the possibility of automatize the test execution and results analysis -using for example a Python program that checks each log and searches for "FAILURE" strings, and so on.
[This gist](https://gist.github.com/jlesech/3089916) contains a very nice example of how to use assertions in the Arduino board, and its indeed used in Beethduino project.


### CODE COVERAGE
[Code coverage](https://en.wikipedia.org/wiki/Code_coverage) is a measure to describe the degree which the source code of a program is executed when a particular test suite runs.
The most source code is executed, the higher the chance to detect bugs. Beethduino tests are designed to ensure that all components -both hardware or software- work as intended.
Thus, the goals of Beethduino tests are:
- Test each function at least once.
- Test each possible execution path at least once.
- If the operation is critical, test each single statement at least once.
- Test each physical component at least once.
- Test the integration of all previous aspects at least once.
Basically, the goal is to cover all the project, and find and fix any possible error.


### TARGET PLATFORM
All tests have been designed to be executed in the TARGET platform, that is, the Arduino board -in this case, a SunFounder UNO R3. This is due to several considerations:
- Executing tests in the target platform ensures that the observed behaviour and results will be replicated in the final product.
- Executing tests in the target platform saves time. Instead of simulate or emulate the board (HOST testing), the checkings are carried out directly in the final hardware.
- Executing tests in the target platform ensures that errors encountered are related to the final hardware, and not to the host environment used to replicate the board.

Environment boundaries and platform problems are avoided, like different storage sizes for same data types, different clock speeds, interruption handling policies and so on. 
This is the reason to connect the prototype to the computer, and load/run the tests directly over the board.


### BEETHDUINO CUSTOM LIBRARY
The test are performed using the library version of **Beethduino** code. In this way, the test code can be fully directed to assertions and checkings, without need
to put the original code in the same file.
Basically, the "Cyclic Executive" code -the code inside the loop() functions that runs infinitely- is turned into a library. This allows to access individual components of the code
like functions and most important, pins and variables, without the need of executing a whole cycle. In this way tests can, for example, force a pin to go "high", and check inmediately if the
related variable has been updated. The control over the main functionality is  total.
The *Beethduino library* is written following the [official tutorial of Arduino](https://www.arduino.cc/en/Hacking/LibraryTutorial).