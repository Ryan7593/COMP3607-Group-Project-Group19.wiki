BlueJ Telemetry Analytics Plugin
COMP3607 — Code Documentation
Project version: 1.0
Repository: https://github.com/Ryan7593/COMP3607-Group-Project-Group19.git
Demonstration: [INSERT ACCESSIBLE DEMO VIDEO LINK]

**1.1 Project purpose**

The BlueJ Telemetry Analytics Plugin is a Java extension intended to observe programming activity in the BlueJ IDE and produce reports that help summarize a programming session. It listens for project/package, compilation, class, and method-invocation events, and monitors changes in open Java editors. Events are stored in memory, analyzed, and exported as JSON and PDF reports.
The project is designed to make activity during programming sessions easier to review, including compilation attempts, compilation errors, program execution, editor activity, and changes to classes.

**1.2 Team and contributions**

Sanjay Ramoutar - 816044948
Contributions: Telemetry Data Collection, Data Formatting, Export (JSON) and Reporting (PDF), Unit Testing and Quality Assurance (JUnit)

Samara Du Pont - 816044790
Contributions: Telemetry Data Collection, Data Formatting, Export (JSON) and Reporting (PDF), Unit Testing and Quality Assurance (JUnit)

Ryan Mc Comie - 816046500
Contributions: Telemetry Data Collection, Data Formatting, Export (JSON) and Reporting (PDF), Unit Testing and Quality Assurance (JUnit)

**1.3 Scope and objectives**

Telemetry Data Collection: 
This must listen for and record key student actions within BlueJ such as project and class lifecycle, editor interactions, compilation events, execution events

Data Formatting, Export (JSON) and Reporting (PDF): 
This must serialise all collected telemetry events into a well-structured, time-stamped JSON schema such as ensure the JSON output is clean, easily parseable, and includes session metadata (e.g., student ID placeholder, total session duration, total compilation attempts), process the collected telemetry to generate a professional PDF report at the end of a session or on manual export, include visual or tabular summaries.

Unit Testing and Quality Assurance (JUnit):

This must include comprehensive JUnit 5 test suites to validate internal components independently of the BlueJ GUI interface, as such, test suites must achieve a minimum code coverage target (e.g., 75%+) and cover telemetry parser & event listeners, have a JSON serialiser, report data aggregators.

Scope:
This plugin will monitor user interactions within BlueJ to collect telemetry data such as project opening and closing, program execution, compilation errors and compilation attempts. The timestamps for these events will be recorded and used to calculate the time intervals between consecutive compilations. Error logging will track the number of compilation errors and their associated timestamps without gathering detailed error diagnostics. This plugin will track when source code has been edited without recording the content of the code. However, keystrokes, mouse movements and interactions outside BlueJ will be excluded to protect user privacy and avoid unnecessary complexity.

The plugin shall generate a structured JSON file and a PDF report summarizing the telemetry data collected during the individual coding sessions. The JSON file will include timestamped events and key-value pairs such as session_duration, total_compilations, successful_compilations, failed_compilations, total_errors, total_executions, and average_time_between_compilations. The PDF report will be a maximum of 3 pages and will include a summary table displaying these key-value pairs as well as two visualization charts: a bar chart comparing successful and failed compilations and a timeline chart illustrating compilation activity throughout the session. This report will focus on individual coding sessions rather than long-term user analytics.


The plugin will be developed in Java using the BlueJ Extensions API and packaged as a Maven project. It shall incorporate the Observer, Adapter, and Command design patterns while adhering to SOLID principles. Observer will monitor BlueJ events, Adapter will standardise telemetry data, and Command will encapsulate user actions as objects for processing. Events will be temporarily stored in memory and processed using background threads to minimise any performance disruption. Our plugin will track one coding session at a time and save collected data locally upon completion. JUnit5 tests will verify functionality while GitHub will support collaboration and version control.
