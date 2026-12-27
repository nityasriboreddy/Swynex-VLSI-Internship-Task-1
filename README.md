SWYNEX TECHNOLOGIES 
VLSI DESIGN INTERNSHIP 
README 
Task 01 – Specify Logic 
Organization: Swynex Technologies 
Project: Digital Controller 
Task Number: 01 – Specify Logic 
1. Introduction 
This README provides an overview of the work completed for Task 01 – Specify Logic as 
part of the SWYNEX Technologies VLSI Design Internship. 
The main objective of this task was to understand the working of a digital controller by 
analysing the given practice dataset and identifying the relationship between its input signals 
and expected output. 
The work included preparing a truth table, deriving the Boolean expression, documenting 
clock and reset assumptions, and preparing validation test cases. 
2. Source Files Provided 
The following files were provided as part of the internship task and were used as references: 
2.1 Task Brief – task-brief.pdf 
Contains the task description, objectives, and instructions for completing the assigned work. 
2.2 Learning Guide – learning-guide.pdf 
Provides basic guidance and concepts required to understand and complete the task. 
2.3 Practice Data – practice-data.csv 
Contains 16 sample records with input signals and their corresponding expected output 
values. It was used to analyse the digital controller's logic behaviour. 
2.4 Data Dictionary – data-dictionary.csv 
Explains the fields used in the practice dataset, including reset, enable, input signals, and 
expected output. 
2.5 Validation Template – validation-template.csv 
Provides a predefined structure for recording test cases, expected results, observed results, 
validation status, and supporting evidence. 
2.6 Submission Checklist – submission-checklist.pdf 
Provides the requirements to be followed while preparing and submitting the task 
deliverables. 
3. Project Deliverables 
The following deliverables were prepared as part of Task 01. 
3.1 Truth Table – Swynex_Task01_Working 
Click here to view the Truth Table 
truth table.xlsx
Contains all 16 possible input combinations along with their corresponding expected output 
values. It was used to understand the logic behaviour and derive the Boolean expression. 
3.2 Clock and Reset Report – Task01_Report 
Click here to view the Technical Report 
Logic_Specification_Report
Documents the clock and reset assumptions, reset behaviour, and important design 
considerations based on the available task information. 
3.3 Validation File 
Click here to view the Validation File 
validation-template.xlsx
Contains the selected validation test cases, expected results, observed results, and 
validation status. It covers normal input conditions, missing input conditions, and invalid 
binary input conditions. 
4. Tools Used 
The following tools were used to complete and organize the task: 
● Google Sheets: Used to prepare the truth table and validation records. 
● Google Docs: Used to prepare the technical report and README documentation. 
● GitHub: Used for organizing and maintaining the project documentation and 
deliverables. 
5. Logic Specification 
After analysing all 16 input combinations in the supplied practice dataset, the following 
Boolean expression was derived: 
Y = R' · E · A · B 
Where: 
● Y – Expected output 
● R' – Complement of Reset 
● E – Enable signal 
● A – Input A 
● B – Input B 
● · – AND operation 
The expression indicates that the output becomes HIGH only when Reset is LOW and 
Enable, Input A, and Input B are all HIGH. 
When Reset is HIGH, the output remains LOW regardless of the other input conditions. 
6. Work Process Followed 
The task was completed through the following steps: 
1. Reviewed the task brief and learning guide. 
2. Studied the supplied practice dataset and data dictionary. 
3. Analysed all 16 input combinations and their expected outputs. 
4. Prepared the complete truth table using Google Sheets. 
5. Identified the conditions required to produce a HIGH output. 
6. Derived the Boolean expression from the truth table. 
7. Documented clock and reset assumptions in the technical report. 
8. Prepared validation test cases using the supplied validation template. 
9. Organized the completed files and prepared the README documentation. 
7. Design Assumptions 
The following assumptions were considered while preparing the logic specification: 
● All input signals are considered binary values (0 or 1). 
● Reset is treated as an active-HIGH signal. 
● Reset is given priority over the Enable signal. 
● When Reset is HIGH, the expected output is LOW. 
● When Reset is LOW, the output becomes HIGH only when Enable, Input A, and Input 
B are all HIGH. 
● Since no clock signal or timing details were specified in the supplied practice dataset, 
the derived logic is treated as combinational. 
● No specific clock frequency or active clock edge has been assumed. 
8. Limitations 
The supplied practice dataset defines the relationship between the input signals and 
expected output. 
However, it does not provide additional timing information or details about clock frequency, 
active clock edge, or synchronous and asynchronous reset implementation. 
The expected behaviour for missing or invalid input values is also not completely defined in 
the original logic specification. 
Therefore, these conditions have been identified separately during validation rather than 
introducing unsupported design behaviour. 
9. Validation Summary 
Validation test cases were prepared to check different input conditions. 
The following categories were considered: 
● Normal Input Condition: Checks the expected output for valid binary inputs. 
● Missing Input Condition: Identifies the behaviour when an input value is 
unavailable. 
● Invalid Input Condition: Identifies cases where the input does not follow the 
expected binary format. 
Expected results were documented for the selected cases. Observed results and Pass/Fail 
status should reflect actual testing evidence. Cases that require additional design 
specifications or implementation testing are kept separately identified. 
10. Conclusion 
Task 01 provided an opportunity to understand the basic logic specification of a digital 
controller using a given practice dataset. 
The truth table helped identify the relationship between the input and output signals, while 
the Boolean expression represented the simplified logic behaviour. 
The technical report documented the design assumptions and limitations, and the validation 
file provided a structured approach to checking different input conditions. 
Overall, the task helped develop a basic understanding of digital logic analysis, Boolean 
expression derivation, documentation, and validation practices used in VLSI design. 
Prepared for: SWYNEX Technologies – VLSI Design Internship 
Project: Digital Controller 
Task: 01 – Specify Logic# Swynex-VLSI-Internship-Task-1
My Internship Task 1 Project
