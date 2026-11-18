BlueJ Telemetry Analytics Plugin

COMP3607 - Code Documentation

Project version: 1.0

Repository: https://github.com/Ryan7593/COMP3607-Group-Project-Group19.git

Demonstration: [INSERT ACCESSIBLE DEMO VIDEO LINK]


**1. Introduction to Members, Purpose, Scope, Objectives**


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


**2. System Overview and Architecture**


**2.1 Architecture**

BlueJ integration: TelemetryAnalyticsPlugin registers listeners with BlueJ and receives IDE events.

Editor monitoring: EditorTracker discovers open Java editors and EditorActivityListener receives document-change callbacks.

Event model and storage: TelemetryEvent represents one timestamped observation and TelemetryCollection keeps a list of events.

Analysis: TelemetryAnalytics counts events, measures intervals, and groups compilation errors.

Reporting: JSONExporter creates machine-readable JSON and PDFReportGenerator produces a PDF report using Apache PDFBox.

Session lifecycle: TelemetrySession records start/end times and calculates elapsed duration.


**2.2 Class Diagram**


<img width="1833" height="1825" alt="BlueJ Telemetry Analytics Plugin UML Class Diagram" src="https://github.com/user-attachments/assets/7135e9f6-bfc1-478c-9e21-38c50aba08e0" />


**2.3 Design Patterns and Principles**


Observer pattern - implemented through listener APIs


TelemetryAnalyticsPlugin implements BlueJ listener interfaces, and EditorActivityListener implements DocumentListener. BlueJ/editor objects notify registered listeners when events occur. The plugin converts these notifications into telemetry records. This separates event sources from the code reacting to events.

Code references: TelemetryAnalyticsPlugin.startup() registers listeners, EditorTracker.trackEditors() calls editor.addDocumentListener(listener), EditorActivityListener.textReplaced() handles editor notifications.

Adapter pattern

The BlueJ event callbacks translate external API event objects into the project's internal TelemetryEvent representation. This provides an adapter design pattern between BlueJ data and the analytics/export code.

Code references: TelemetryAnalyticsPlugin.compileError() extracts BlueJ compiler details and creates a TelemetryEvent, invocationFinished() maps invocation exit types into internal event types.

Command pattern

The BlueJ Telemetry Analytics Plugin uses a Command design pattern to organize its report-generation functionality.

Code References: TelemetryAnalyticsPlugin.exportReports() coordinates report generation by invoking JSONExporter.export() to produce the JSON report and PDFReportGenerator.generateReport() to produce the PDF report.


SOLID principles - evidence and limitations


Single Responsibility Principle: TelemetryEvent, TelemetryCollection, TelemetryAnalytics, and the exporters have distinct primary responsibilities. 

Open/Closed Principle: New event types can be stored as strings.

Liskov Substitution Principle: The plugin and document listener implement required framework interfaces.

Interface Segregation Principle: BlueJ supplies separate listener interfaces for different event categories. The plugin implements several interfaces because it handles those categories.

Dependency Inversion Principle: The analytics and exporters consume project data classes rather than BlueJ event objects, reducing coupling.

Pattern Benefits: Event listeners decouple notification from observation, the internal event model allows aggregation/export without a live BlueJ UI, separate exporters make output formats easier to maintain and test.


**2.3 Main Classes and Responsibilities**


**TelemetryAnalyticsPlugin**

Primary Responsibility: BlueJ extension entry point, event callbacks, session control, automatic exports

Methods to take note of: startup, terminate, packageOpened, packageClosing, compileStarted, compileError, compileSucceeded, compileFailed, compileWarning, invocationFinished

**EditorTracker**

Primary Responsibility: Discover and attach/remove listeners for open editors using a JavaFX timeline

Methods to take note of: startTracking, trackEditors, stopTracking

**EditorActivityListener**

Primary Responsibility: Record editor changes and calculate time intervals between edits

Methods to take note of: textReplaced, getActiveTime, getIdleTime

**TelemetryEvent**

Primary Responsibility: Store event type, project, timestamp, and optional error/activity/class/method details

Methods to take note of: Constructor; getters and setters

**TelemetryCollection**

Primary Responsibility: Add, retrieve, count, and clear recorded events

Methods to take note of: addEvent, getEvents, getEventCount, clearEvents

**TelemetrySession**

Primary Responsibility: Track session start, end, and duration

Methods to take note of: startSession, endSession, getSessionDuration, getStarted, getEnded

**TelemetryAnalytics**

Primary Responsibility: Aggregate compilation, execution, error, and editor activity data

Methods to take note of: getTotalCompilations, getSuccessfulCompilationsCount, getFailedCompilationsCount, getErrorCount, getExecutionCount, getAverageTimeBetweenCompilations, getTotalActiveTime, getTotalIdleTime, getErrorFrequency

**JSONExporter**

Primary Responsibility: Serialize session metadata, analytics, and events as JSON

Methods to take note of: export

**PDFReportGenerator**

Primary Responsibility: Produce a session summary, event timeline, and error-frequency pages

Methods to take note of: generateReport


**3. JavaDocs Documentation**

Main Classes 

https://ryan7593.github.io/COMP3607-Group-Project-Group19/apidocs/

Test Classes

https://ryan7593.github.io/COMP3607-Group-Project-Group19/testapidocs/


**4. Testing, Evaluation**


4. Testing and Evaluation

4.1 Testing Approach

The BlueJ Telemetry Analytics Plugin was tested using JUnit 5 within the maven package. The aim was to verify the main functionality of the internal components of the system independent of the BlueJ interface. This allowed the data collection, analytics, JSON exporter and PDF generator to be tested in a controlled manner.

4.2 Testing Classes 

1) TelemetryCollectionTest - Tests the storage, retrieval and clearing of the telemetry events.

2) TelemetrySessionTest - Tests the creation of the telemetry sessions and calculation of session duration 

3) TelemetryAnalyticsTest - tests the calculations done on collected telemetry data, including compilation counts, execution counts, active vs idle times, compilation timing and error frequency.

4) EditorActivityListenerTest - Tests whether or not editor activity is correctly converted into telemetry events.

5) JSONExporterTest - Tests whether telemetry information is successfully exported to a valid JSON file containing the expected data.

6) PDFReportGeneratorTest - Tests whether or not a PDF report can successfully be generated from collected telemetry data.

4.3 Running the Tests 

The test suite can be executed from the root directory terminal using: 

`mvn test` 	or 	`mvn clean test`

Maven automatically locates and executes the tests contained in:

`src/test/java/comp3607project`

When the tests were executed, the result was a BUILD SUCCESS message within the terminal.

4.4 Scope Coverage

The test suite covers the main internal components and core data processing functionality. The focus was placed on the parts of the application that could be tested independently of the BlueJ interface, including telemetry storage, session management, analytics calculation, editor activity handling, JSON exportation and PDF report generation.
The automated tests provide strong coverage of the internal application logic, particularly the classes responsible for telemetry data and producing reports. This helps verify that calculations such as active time and idle time, compilation statistics, execution counts and error counts behave as expected under different test conditions.
Some parts of the project such as the TelemetryAnalyticsPlugin and EditorTracker, depend directly on BlueJ components. These classes are more difficult to test in isolation as they rely on the events and objects provided by the BlueJ environment. Their behavior was therefore evaluated mainly through integration testing by installing and running the extension inside BlueJ.
Overall, the testing approach combined automated unit testing for the internal logic with direct BlueJ integration testing for environment dependent functionality. This provides a practical way to evaluate both the individual components of the internal system and the behaviour of the complete plugin during real coding sessions.

[link to video]

**5. How to Setup / Run**


**5.1 Prerequisites**

- BlueJ 6.0.1, with its extension API available.
- JDK 21 for the Maven compilation target.
- Apache Maven.
- A Java-capable editor such as VS Code (optional).
- On Windows, BlueJ's JAR is expected at C:/Program Files/BlueJ/lib/bluej.jar.

**5.2 Build and Test**

In a terminal, enter the following:

`mvn clean compile`
`mvn test`
`mvn clean package`

compile is what compiles the code.
test is what runs the configured unit tests.
package is what creates a JAR file. 

**5.3 Install and Run in BlueJ**

1. Successfully build the project with mvn clean package.

2. Locate the generated extension JAR in the Maven target folder.

3. Follow BlueJ 6.0.1's extension installation procedure to make that JAR available to BlueJ. Confirm the extension is recognized and enabled. The installation path and packaging behavior must be checked against the target BlueJ installation.

4. Open a Java project in BlueJ.

5. Edit a Java class, compile it successfully, deliberately introduce a compile error, and run a method or program.

6. Close the tracked package(s) or exit BlueJ so the session can end.

7. Check the current user's home directory for the timestamped JSON and PDF reports.

8. Open the JSON in a text editor and the PDF in a PDF reader. Confirm that the observed actions appear in the reports.






