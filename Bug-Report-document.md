Use the following format for each bug: 

Problem report number
* Who does this code concern: 
• Reported by
• Date reported
• Program (or component) name
• Release number
• Version (build) identifier
Configuration(s): HW and SW configurations
• Report type: e.g., coding, design issue, etc.
• Can reproduce: yes / no / sometimes / unknown.
• Severity: assigned by tester.
• Priority: assigned by devs/proj. manager.
• Problem summary: 1-line
• Key words
• Problem description and how to reproduce it 
Suggested fix
• Status: Tester fills this in. Open / closed /
resolved
• Resolution: project manager owns this
– pending/fixed/Cannot reproduce/Duplicate/etc.
• Resolved by: Name or Not Yet


Yadon

Kamil
Problem Report Number:  1
Reported By:  Kamil Ginyatov
Date Reported: 2024/03/23
Program Name: Event Scheduling Logic
Version: 1.0
Configurations: Java Application Environment
Report Type: Coding Bug
Can Reproduce: Yes
Severity: Medium
Problem Summary: Logical errors and not fully done checks in the event scheduling function

Problem Description and Steps to Reproduce:

**## Redundant Null Check:** The condition “if(minEventDate.getValue() == null || minEventDate.getValue() == null)” checks minEventDate.getValue() twice instead of checking both minEventDate.getValue() and maxEventDate.getValue(). 
Steps to fix it: 
Leave maxEventDate as null and set minEventDate
**## Date and Time Comparison Logic:** The logic is correct for identifying when the max date is before the min date but does not check for scenarios where the dates are the same but the end time is before the start time. 
Steps to fix it: 
Set minEventDate and maxEventDate to the same value
Set the end time earlier than the start time
## **Potential Infinite Loop:** If a suitable time slot is not found, the loop will keep looking for the spot which doesn't exist.   
Steps to fix it: 
Provide conditions that make it impossible to schedule the event within the given criteria and stop the loop


Dursen

Jonah

David
