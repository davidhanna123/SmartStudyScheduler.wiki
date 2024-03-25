Use the following format for each bug: 

Problem report number
• **Who does this code concern**: 
• **Reported by**:
• **Date reported**:
• **Program (or component) name**:
• **Release number**:
• **Version (build) identifier**:
• **Configuration(s)**: HW and SW configurations
• **Report type**: e.g., coding, design issue, etc.
• **Can reproduce**: yes / no / sometimes / unknown.
• **Severity**: assigned by tester. Low/Medium/High/Very High
• **Priority: assigned by devs/proj. manager.**:
• **Problem summary**: 1-line
• **Key words**:
• **Problem description and how to reproduce it**: 
• **Suggested fix**:
• **Status**: Tester fills this in. Open / closed / resolved
• **Resolution: project manager owns this**: pending/fixed/Cannot reproduce/Duplicate/etc.
• **Resolved by: Name or Not Yet**:


### Yadon

• Problem Report Number: kg1
• Who does this code concern: Yadon (Event scheduling Functionality) 
• Reported By:  Kamil Ginyatov
• Date Reported: 2024/03/23
• Program Name: Event Scheduling Logic
• Release Number: 1
• Version: (build)
• Configurations: Java Application Environment
• Report Type: Coding Bug
• Can Reproduce: Yes
• Severity: Medium
• Priority: Medium
• Problem Summary: Logical errors and not fully done checks in event scheduling function
• Key words: Null check, date comparison, time comparison, infinite loop

• Problem Description and How to Reproduce it:
• Redundant Null Check: The condition “if(minEventDate.getValue() == null || minEventDate.getValue() == null)” checks minEventDate.getValue() twice instead of checking both minEventDate.getValue() and maxEventDate.getValue(). 
Steps to fix it: 
Leave maxEventDate as null and set minEventDate
• Status: Closed
• Resolution: Suggestion followed.
• Resolved by: Yadon Kassahun

• Problem Report Number: kg2
• Who does this code concern: Yadon (Event scheduling Functionality) 
• Reported By:  Kamil Ginyatov
• Date Reported: 2024/03/23
• Program Name: Event Scheduling Logic
• Release Number: 1
• Version: (build)
• Configurations: Java Application Environment
• Report Type: Coding Bug
• Can Reproduce: Yes
• Severity: Medium
• Priority: High
• Problem Summary: Logical errors when auto-scheduling 
• Key words: event scheduling, iteration over dates, boundaries check

• Problem Description and How to Reproduce it:
• The code which is designed to set up events doesn't work right if the start and end dates are in different months or years. It looks like it only checks within the same month and year. This means if you try to schedule an event that begins in one month and ends in the next or over the new year, it won't schedule properly. 
Steps to fix it: 
Change the code so it can handle events that go from one month to another or from one year to the next. It should look at every day between the start and end date, even if those dates are in different months or years, to make sure the event can be scheduled for the correct times. 
• Status: Closed
• Resolution: Suggestion followed. Two more methods were created to take those two unconsidered cases into account.
• Resolved by: Yadon Kassahun 

• Problem Report Number: kg3
• Who does this code concern: Yadon (Event scheduling Functionality) 
• Reported By:  Kamil Ginyatov
• Date Reported: 2024/03/23
• Program Name: Event Scheduling Logic
• Release Number: 1
• Version: (build)
• Configurations: Java Application Environment
• Report Type: Coding Bug
• Can Reproduce: Yes
• Severity: Medium
• Priority: Medium
• Problem Summary: Potential Infinite loop 
• Key words: time slot search, infinite loop
• Potential Infinite Loop: If a suitable time slot is not found, the loop will keep looking for the spot which doesn't exist.   
Steps to fix it: 
Provide conditions that make it impossible to schedule the event within the given criteria
• Status: Closed
• Resolution: Error was not replicable. I am assuming this was an issue due to how the user interacted with the ui. Please give more details if you encounter this again.
• Resolved by: Yadon Kassahun

• Suggested Fix: 
- Correct the redundant null check to ensure that both ‘minEventDate’ and ‘maxEventDate’ are evaluated. 
- Change the code so it can handle events that go from one month to another or from one year to the next. It should look at every day between the start and end date, even if those dates are in different months or years, to make sure the event can be scheduled for the correct times. 
- Provide conditions that make it impossible to schedule the event within the given criteria and stop the loop

• Problem report number: jo1 
• Who does the code concern: Yadon
• Reported by: Jonah Ottini
• Date reported: 2024/03/22
• Program name: Event adding
• Release number: itr1
• Version identifier: itr1 
• Configuration(s): Java Application Environment
• Report type: design issue
• Can reproduce: yes
• Severity: Medium. 
• Priority: Medium
• Problem summary: Starting time and duration are only able to be added in hour. No option to add minutes.
• Key words: Event adding, starting time, duration

• Problem description and how to reproduce it: Because there is only an int option for starting time and duration of events, they are only able to be created using an hour for both fields. 
• Suggested fix: Use the minuteModifier class in the business logic to add a minute modifier option for events. 
• Status: Open
• Resolution: 
• Resolved by: Not yet


### Kamil

Problem report number: yk1
• Who does this code concern: Kamil
• Reported by: Yadon Kassahun
• Date reported: 3/22/2024
• Program (or component) name: Reminder adding
• Release number: itr1
• Version (build) identifier: itr1 
• Configuration(s): Operating System: Windows 10 or 11 (64-bit) or macOS / Java Development Environment: JDK 11 / Integrated Development Environment: IntelliJ IDEA / Eclipse IDE / JavaFX Library: JavaFX SDK 11 / Database System: PostgreSQL / Web Browser: Google Chrome (Version 98) / Testing Tools: JUnit / TestFX / Version Control System: Git / Build and Dependency Management: Apache Maven / Gradle
• Report type: Unconsidered UI interaction case
• Can reproduce: yes
• Severity: Medium
• Priority: High
• Problem summary: The expected input for the time offset is an integer so string inputs throw exceptions.
• Key words: Unexpected input, String, Integer, Case, throws exception
• Problem description and how to reproduce it: Click on Add Event, Click on Add Reminder, Enter String for the title, a string for the description, choose a date and a time, enter a string of letters for the offset, and click on Save Reminder. This will throw an exception.
Suggested fix: Create an if else statement at the beginning of the event handler method for the Save Reminder button. Check the type of the input and display an error message on the GUI if the input is a string. 

• Status: Open
• Resolution: project manager owns this pending/fixed/Cannot reproduce/Duplicate/etc.
• Resolved by: Name or Not Yet

Problem report number: yk2
• Who does this code concern: Kamil
• Reported by: Yadon Kassahun 
• Date reported: 3/22/2024
• Program (or component) name: Reminder adding
• Release number: itr1
• Version (build) identifier: itr1 
• Configuration(s): Operating System: Windows 10 or 11 (64-bit) or macOS / Java Development Environment: JDK 11 / Integrated Development Environment: IntelliJ IDEA / Eclipse IDE / JavaFX Library: JavaFX SDK 11 / Database System: PostgreSQL / Web Browser: Google Chrome (Version 98) / Testing Tools: JUnit / TestFX / Version Control System: Git / Build and Dependency Management: Apache Maven / Gradle
• Report type: Unconsidered UI interaction case
• Can reproduce: yes
• Severity: Medium
• Priority: High
• Problem summary: Clicking on Save Reminder without filling in any of the input boxes throws an exception which is not handled.
Key words: Unexpected input, no Input, Case, throws exception
• Problem description and how to reproduce it: Click on Add Event, click on Add Reminder, leave all the fields on the new window empty and click on Save Reminder.
• Suggested fix: Create an if else statement at the beginning of the event handler method for the Save Reminder button. Check if the offset input is null and show an error message accordingly when Save Reminder is clicked.


• Status: Open
• Resolution: project manager owns this pending/fixed/Cannot reproduce/Duplicate/etc.
• Resolved by: Name or Not Yet

Problem report number: yk3
• Who does this code concern: Kamil
• Reported by: Yadon Kassahun 
• Date reported: 3/22/2024
• Program (or component) name: Reminder adding
• Release number: itr1
• Version (build) identifier: itr1 
• Configuration(s): Operating System: Windows 10 or 11 (64-bit) or macOS / Java Development Environment: JDK 11 / Integrated Development Environment: IntelliJ IDEA / Eclipse IDE / JavaFX Library: JavaFX SDK 11 / Database System: PostgreSQL / Web Browser: Google Chrome (Version 98) / Testing Tools: JUnit / TestFX / Version Control System: Git / Build and Dependency Management: Apache Maven / Gradle
• Report type: Unconsidered UI interaction case
• Can reproduce: yes
• Severity: Medium
• Priority: High
• Problem summary: The expected input for the time offset is an integer and string inputs throw exceptions when the input is null (when the user leaves it blank).
• Key words: Unexpected input, null input, no input, Case, throws exception 
• Problem description and how to reproduce it: Click on Add Event, Click on Add Reminder, Enter String for the title, a string for the description, choose a date and a time, enter a string of letters for the offset, and click on Save Reminder
• Suggested fix: Create an if else statement at the beginning of the event handler method for the Save Reminder button. Check the type of the input and show an error message accordingly when Save Reminder is clicked. 

• Status: Open
• Resolution: project manager owns this pending/fixed/Cannot reproduce/Duplicate/etc.
• Resolved by: Name or Not Yet

### Dursen

### Jonah

### David

Problem report number: yk4
• Who does this code concern: David
• Reported by: Yadon Kassahun 
• Date reported: 3/23/2024
• Program (or component) name: Repeating event adding
• Release number: itr2
• Version (build) identifier: itr2 
• Configuration(s): Operating System: Windows 10 or 11 (64-bit) or macOS / Java Development Environment: JDK 11 / Integrated Development Environment: IntelliJ IDEA / Eclipse IDE / JavaFX Library: JavaFX SDK 11 / Database System: PostgreSQL / Web Browser: Google Chrome (Version 98) / Testing Tools: JUnit / TestFX / Version Control System: Git / Build and Dependency Management: Apache Maven / Gradle
• Report type: Unconsidered logical database operation issue
• Can reproduce: yes
• Severity: Very High
• Priority: Very High
• Problem summary: The repeating events database adding method in DBops does not account for overlaps of events in the database and the first version(first week’s version) of the repeating event to be added.
• Key words: Overlapping, first day, similar dates and times
• Problem description and how to reproduce it: Click on Add Event, enter a title and description, choose a specific time frame, choose a specific day, choose 0 as the repeat rate, click Finish. Click Add Event again, choose 3 as the repeat rate and enter a different title and description but keep the times and date the same. Click Finish. Check the database and you will see an overlap of two events.
Suggested fix: Go through the events of the database and check if the time and date of the event that is going to be added overlaps with any of the times and dates of each event and display an error message if there is an overlap. (tip: The get all events method from the DBops interface can be used to fetch all the events from the database). 

• Status: Open
• Resolution: project manager owns this pending/fixed/Cannot reproduce/Duplicate/etc.
• Resolved by: Name or Not Yet

Problem report number: yk5
• Who does this code concern: David
• Reported by: Yadon Kassahun 
• Date reported: 3/23/2024
• Program (or component) name: Repeating event adding
• Release number: itr2
• Version (build) identifier: itr2 
• Configuration(s): Operating System: Windows 10 or 11 (64-bit) or macOS / Java Development Environment: JDK 11 / Integrated Development Environment: IntelliJ IDEA / Eclipse IDE / JavaFX Library: JavaFX SDK 11 / Database System: PostgreSQL / Web Browser: Google Chrome (Version 98) / Testing Tools: JUnit / TestFX / Version Control System: Git / Build and Dependency Management: Apache Maven / Gradle
• Report type: Unconsidered logical database operation issue
• Can reproduce: yes
• Severity: Very High
• Priority: Very High
• Problem summary: The repeating events database adding method in DBops does not account for overlaps of events in the database and the repeating versions of the repeating event to be added(the events in the following weeks).
• Key words: Overlapping, repeating days, similar dates and times
• Problem description and how to reproduce it: Click on Add Event, enter a title and description, choose a specific time frame, choose a specific day, choose 0 as the repeat rate, click Finish. Click Add Event again, choose 3 as the repeat rate, choose a day that is exactly a week before the previously added event as the day and enter a different title and description but keep the times and date the same. Click Finish. Check the database and you will see an overlap of two events.
• Suggested fix: In the database adding method, go through the events of the database and check if the time and date of all the repeating versions of the event that is going to be added overlaps with any of the times and dates of each event in the database and display an error message if there is an overlap. (tip: The get all events method from the DBops interface can be used to fetch all the events from the database). 

• Status: Open
• Resolution: project manager owns this pending/fixed/Cannot reproduce/Duplicate/etc.
• Resolved by: Name or Not Yet



