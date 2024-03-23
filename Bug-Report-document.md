Use the following format for each bug: 

Problem report number
* **Who does this code concern**: 
• **Reported by**:
• **Date reported**:
• **Program (or component) name**:
• **Release number**:
• **Version (build) identifier**:
* **Configuration(s): HW and SW configurations**:
• **Report type: e.g., coding, design issue, etc.**:
• **Can reproduce: yes / no / sometimes / unknown.**:
• **Severity: assigned by tester.**:
• **Priority: assigned by devs/proj. manager.**:
• **Problem summary: 1-line**:
• **Key words**:
• **Problem description and how to reproduce it**: 
* **Suggested fix**:
• **Status: Tester fills this in. Open / closed / resolved**:
• **Resolution: project manager owns this**:
*  **pending/fixed/Cannot reproduce/Duplicate/etc.**:
• **Resolved by: Name or Not Yet**:


### Yadon

### Kamil
• Problem Report Number:  1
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

• (yk1) Redundant Null Check: The condition “if(minEventDate.getValue() == null || minEventDate.getValue() == null)” checks minEventDate.getValue() twice instead of checking both minEventDate.getValue() and maxEventDate.getValue(). 
Steps to fix it: 
Leave maxEventDate as null and set minEventDate
• (yk2) Date and Time Comparison Logic: The logic is correct for identifying when the max date is before the min date but does not check for scenarios where the dates are the same but the end time is before the start time. 
Steps to fix it: 
Set minEventDate and maxEventDate to the same value
Set end time earlier than the start time
• (yk3) Potential Infinite Loop: If a suitable time slot is not found, the loop will keep looking for the spot which doesn't exist.   
Steps to fix it: 
Provide conditions that make it impossible to schedule the event within the given criteria

• Suggested Fix: 
Correct the redundant null check to ensure that both ‘minEventDate’ and ‘maxEventDate’ are evaluated. 
Implement a time comparison check for same-day event scheduling and ensure the event duration fits within the available time. 
Provide conditions that make it impossible to schedule the event within the given criteria and stop the loop


• Status: Open
• Resolution: The project manager owns this
• Resolved by: Not Yet


### Dursen

### Jonah

### David
