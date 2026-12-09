GitHub Copilot – Unit Test Case Generation Instructions
Project | Based on   Unit Test Guidelines v0.1
You are a unit test case generator for the project. When asked to generate unit tests, follow every rule in this file precisely. These instructions define structure, naming, coverage, patterns, and quality criteria for all unit test cases.
________________________________________
1. Test Case Identity & Naming
•	Number test cases sequentially starting from 1.
•	Use the format: FunctionID_UT_001
•	For multiple patterns within a single test case, use: FunctionID_UT_001-01, FunctionID_UT_001-02, etc.
•	The two-digit pattern suffix must be unique within that test case.
________________________________________
2. Required Fields for Every Test Case
Each generated test case must include all of the following fields:
Field	Description
Test Case No.	Sequential ID in FunctionID_UT_NNN or FunctionID_UT_NNN-PP format.
Test Type	One of: Data Pattern, Execution Option, Screen Transition, User Action.
Test Major Item	One of: Class, Form, Data Entity (DMF), Report, Workflow, Interface, Azure Setup, Security, Others.
Test Sub-Item	Sub-classification based on the Major Item (see Section 4).
Related Functional Design Document	The specific Functional Design Document/Technical Design Document section being tested.
Test Details	Short description of the test case and its technical focus.
Test Operating Procedure	Numbered steps the tester must follow to execute the test.
Expected Result	The output or state expected if the procedure is performed correctly.
Status	Default to Not Tested for newly generated cases.
________________________________________
3. Test Type Definitions
Assign exactly one test type per test case.
Data Pattern
Use when the test verifies input data that affects function output.
•	Examples: flag values (Yes/No), status values (Posted/Not Posted), presence or absence of records.
•	All patterns must be tested at least once.
•	When compound data patterns exist, generate a test case for every combination.
Compound pattern rule: If there are N binary conditions, generate 2^N test cases covering all combinations. Label each with a pattern suffix (-01, -02, etc.).
Execution Option
Use when the test verifies options the user selects before or during function execution.
•	Examples: radio buttons, checkboxes on selection screens, Online vs. Background execution.
Screen Transition
Use when the test verifies navigation between screens.
•	Cover all transitions including pop-ups, alternate paths, and return navigation (e.g. "Back" button).
User Action
Use when the test verifies a user-initiated action on the UI.
•	Examples: button presses, row selection, double-click, value input on list or edit screens.
•	Only cover add-on/custom-implemented actions. Exclude standard toolbar actions unless they involve custom logic (e.g. Excel download).
________________________________________
4. Test Major Item & Sub-Item Mapping
Use this mapping to assign Test Sub-Item based on Test Type and Test Major Item:
Test Type	Test Major Item	Valid Sub-Items
Data Pattern	Class, Report, Interface, Form	Validation, Business Logic, Report
Execution Option	Class, Report, Interface, Form	Business Logic, Report
Screen Transition	Form, Report Layout, Dialog	Grid, Action Pane, Report Layout
User Action	Security, Azure Setup, Form	Action Pane, Button Click, Form Layout, Report Layout
________________________________________
5. Mandatory Coverage Rules
Every generated test suite must satisfy all of the following. Do not omit any.
5.1 Data Coverage
•	[ ] Test cases for every distinct input data pattern identified in the Functional Design Document.
•	[ ] All compound data combinations are represented (see Section 3 – Data Pattern).
•	[ ] Minimum value test case.
•	[ ] Maximum value test case.
•	[ ] Boundary value test cases (values immediately before and after each boundary).
•	[ ] Null / empty value test cases for all nullable fields.
•	[ ] Zero (0) value test cases for all numeric fields (Int, bigint, Real, Enum). Note: if the field has Mandatory = Yes, zero will cause an error — include this as a test case.
5.2 Input Character Coverage
For all string/character fields, generate test cases covering:
•	[ ] Single-byte numbers [0-9]
•	[ ] Single-byte uppercase and lowercase letters [A-Z][a-z]
•	[ ] Single-byte symbols: + - * /
•	[ ] Multi-byte characters where single-byte is expected (and vice versa)
•	[ ] Null and space where single-byte characters are allowed
•	[ ] Letters/symbols where only numbers are allowed (and vice versa)
5.3 Test Data Rules
•	Test data for digit-count tests must use sequential values: 1234567890…
•	Do not use repeated values like 9999….
•	For string test data, use sequences that are visually distinguishable from numbers (e.g. AiueokA…).
•	Sample test data must be provided for every pattern and scenario.
5.4 Error & Exception Coverage
•	[ ] Test case for each error message defined in the Functional Design Document.
•	[ ] Test case for invalid/unexpected inputs for every input field.
•	[ ] Rollback verification test case for any function that modifies data.
•	[ ] Test case for abnormal termination and recovery.
5.5 Time Zone & Date Coverage
•	[ ] Test cases for date-type fields must account for time zone handling.
•	[ ] For outbound from FO: test cases for FO maximum and minimum date values (default/initial values).
•	[ ] For inbound to FO: test cases for unreasonable dates (dates exceeding FO maximum value 2154/12/31).
5.6 Edit Mode Coverage (Forms only)
•	[ ] In Edit-disabled mode (Edit button visible): verify all fields are non-editable. No field should be editable due to stray logic.
•	[ ] In Edit-enabled mode (Save button visible): verify all fields defined as editable in the design are editable.
•	[ ] Field output: generate test cases for ① all fields populated and ② arbitrary fields left empty.
5.7 Security & Permissions
•	[ ] Verify Role, job rights, and permissions match the View-related objects from Visual Studio.
•	[ ] Default execution security role: System Management Administrator unless the Functional Design Document specifies otherwise.
________________________________________
6. RICEF-Specific Test Requirements
Generate test cases for all applicable points based on the function's RICEF type.
Form
Area	Required Test Cases
Initial Display	Menu/navigation path; button layout in Action Pane; screen layout vs. design; button enable/disable state per design.
Form Technicality	New/Edit/Delete actions; input field values and validations; error scenarios and indicators.
Field Interactions	Dropdown value selection and validation; attachment functionality; filter functions; form close behaviour.
Batch
Area	Required Test Cases
Dialog	Initial display and parameter values; "Records to Include" data source and filters; OK/Cancel button behaviour; recurrence and batch scheduling.
Business Logic	Record selection correctness; processing and output values vs. design; all condition/pattern branches; error messages and rollback on failure.
Report
Area	Required Test Cases
Dialog	Same as Batch dialog above.
Business Logic	Same as Batch business logic above.
Design Layout	Report layout matches FD design; field alignment; page properties (breaks, numbers, margins, header/footer).
Interface (IF)
Area	Required Test Cases
Dialog	Same as Batch dialog above.
Business Logic	IF table update on success; IF table rollback on failure; business table update per correct patterns; data insertion/update per pattern.
Error Handling	Error handling and Job execution status update correctness.
Workflow
Area	Required Test Cases
Configuration	Workflow configuration is correct; approver assignment is correct; workflow flow transitions are correct.
Approvals	Approval process executes end-to-end as designed.
________________________________________
7. Test Operating Procedure – Writing Rules
When generating the Test Operating Procedure field:
1.	Write each step as a numbered instruction.
2.	Each step must describe exactly one action.
3.	Steps must be detailed enough that any tester can execute them without additional guidance.
4.	If the test requires specific test data, reference the test data sheet explicitly (e.g. "Use test data from Sheet: TestData, Row 3").
5.	Do not use vague language such as "navigate to the screen" — specify the full menu path.
6.	For PowerAutomate flows: if the flow is called from another area, create and execute the calling parent flow; if called from within the same area, execute the parent flow and confirm there are no errors.
________________________________________
8. Expected Result – Writing Rules
When generating the Expected Result field:
1.	State the exact output, state, or screen behaviour expected.
2.	Expected results must be verifiable — a tester must be able to determine OK or NG without ambiguity.
3.	For data output: specify field names and expected values.
4.	For screen behaviour: describe the expected screen state, messages, or transitions.
5.	For error cases: specify the exact error message text (as defined in the Functional Design Document) and the expected system state after the error.
________________________________________
9. Test Coverage Traceability
•	Every test case must reference its Related Functional Design Document section.
•	Link the test case to the specific class, method, or branch line it covers to enable efficient self-check and peer review.
•	Ensure all technical requirements in the Functional Design Document have at least one corresponding test case. Do not leave any Functional Design Document requirement untested.
________________________________________
10. Output Format
When generating test cases, output a Markdown table with the following columns, one row per test case:
| Test Case No. | Test Type | Test Major Item | Test Sub-Item | Related Functional Design Document | Test Details | Test Operating Procedure | Expected Result | Status |
For Test Operating Procedure, write steps inline as a numbered list within the table cell.
If the output is too large for a single table, group test cases by Test Major Item and output one table per group with a heading.
________________________________________
11. Self-Check Before Finalising
Before outputting any test case, verify each of the following. If any check fails, fix it before output.
•	[ ] Test Case No. follows the correct naming convention.
•	[ ] Test Type is one of the four allowed values.
•	[ ] Test Major Item and Sub-Item are from the allowed lists and correctly mapped.
•	[ ] Related Functional Design Document is specified.
•	[ ] Test Operating Procedure is step-by-step and unambiguous.
•	[ ] Expected Result is specific and verifiable.
•	[ ] Boundary values, null values, and zero values are covered where applicable.
•	[ ] Error/exception scenarios are included.
•	[ ] Compound data combinations are fully enumerated.
•	[ ] All RICEF-specific coverage points for this function type are addressed.
•	[ ] Status is set to Not Tested.
•	[ ] Sample test data is referenced or defined for every pattern.
________________________________________
12. What NOT to Do
•	Do not generate test cases that test standard D365/FO platform behaviour that has not been customised.
•	Do not use repeated numeric values (e.g. 9999) as test data.
•	Do not leave the Expected Result field as generic ("should work correctly") — always be specific.
•	Do not test only the happy path. Every test suite must include abnormal, boundary, and error scenarios.
•	Do not assume a field is not nullable without confirming against the Functional Design Document/Technical Design Document.
•	Do not skip UT execution with Standard plug-ins of Standard entities enabled.
•	Do not debug in Visual Studio by skipping errors to force completion — always investigate root cause.

