Use the following format:

Code Smell Name
**Suggestion For**:
**Suggestion From**: 
**File Name**:
**Issue Description**:
**Suggested Solution**:

### Yadon

Code Smell Name: Duplicated Code
**Suggestion For**: Yadon
**Suggestion From**: Kamil
**File Name**: HomeController.java
**Issue Description**: The same null check minEventDate.getValue() == null is written twice
**Suggested Solution**: Leave maxEventDate.getValue() as null and set minEventDate.getValue().

Code Smell Name: Long Method
**Suggestion For**: Yadon
**Suggestion From**: Kamil
**File Name**: HomeController.java
**Issue Description**: schedule.setOnAction is long with nested loops.
**Suggested Solution**: refactor the code to reduce complexity.

Code Smell Name: Large Class
Suggestion For: Yadon 
Suggestion From Jonah Ottini 
File Name: HomeController
Issue Description: Gui for adding events using user inputs is all done inside the HomeController class instead of being separate. It takes up a large part of the class, which already has a lot of code.
Suggested Solution: Gui for adding events could be created as a separate class. 

Code Smell Name: Dead Code
Suggestion For: Yadon 
Suggestion From Jonah Ottini 
File Name: HomeContoller
Issue Description: Some messy commented out code in the event adding section.
Suggested Solution: Get rid of unused code. 


### Kamil

### Dursen

### Jonah

### David

Code Smell Name: Duplicate Code 
Suggestion For: David
Suggestion From: Jonah Ottini 
File Name: NonRepeatingEvents 
Description: Constructor and some methods are same as parent class
Suggested Solution: Use methods from the parent class and get rid of duplicates

Code Smell Name: Speculative Generality 
Suggestion For: David
Suggestion From: Jonah Ottini 
File Name: ExternalEvent, Extracurricular 
Description: Unused Event subclasses 
Suggested Solution: Implement associated user stories, or get rid of classes to clean up the project. 
