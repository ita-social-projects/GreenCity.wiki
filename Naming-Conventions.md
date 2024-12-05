# Naming Convention for Test Methods

When naming test methods, we follow a specific convention to ensure clarity and consistency. The convention is based on the idea of describing the feature or functionality being tested.

## Format: _featureTestScenario_

**_feature_**: A brief description of the feature or functionality being tested, such as "Is Adult", "Withdraw Money", "Admit Student", etc.

**_TestScenario_**: A phrase that describes the specific scenario or condition under which the test is being performed, such as "If Age is Less Than 18", "When Account is Invalid", "If Mandatory Fields are Missing", etc.


## Examples:

**Example methods:**<br>
boolean isAdult(int age) {...}<br>
boolean withdrawMoney(BigInteger amount, Account account) {...}<br>
Student admitStudent(Student student) {...}<br>

**_isNotAnAdultIfAgeLessThan18_**: This test method checks that the isAdult method returns false when the age is less than 18.<br>
**_failToWithdrawMoneyIfAccountIsInvalid_**: This test method checks that the withdrawMoney method fails or returns an error when the account is invalid.<br>
**_studentIsNotAdmittedIfMandatoryFieldsAreMissing_**: This test method checks that the admitStudent method returns an error or does not admit the student when mandatory fields are missing.<br><br>
This convention helps to create clear and concise test method names that accurately describe the feature being tested and the specific scenario or condition under which the test is being performed. It also makes it easier to understand the purpose of each test method and ensures consistency across the test suite.

# Git branches naming
<pre>Prefixes
 	- bug
	- doc       - to add some documentation 
	- feature
	- test
	- migration - for sql scripts

 - Example ->  bug/234/fix-something
                |   |            |
            prefix  issue       message
</pre>