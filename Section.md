# Event
Model for objects that start and end in the space-time continuum. Superclass for a couple of models relating to sections

|field|type|description|
|---|---|---|
|`meet_days`|`List[string]`|A list containing the days the event takes place (Abbreviations are M: Monday, T: Tuesday, W: Wednesday, R: Thursday, F: Friday)
|`start_time`|`int`|Unix timestamp containing the start time (If only a time, such as for a section rather than a final, disregard date portion when parsing)
|`end_time`|`int`|Unix timestamp containing the end time
|`location`|`string`|Location of the event

# Section
Model for course sections (lectures, discussions, and labs). A subclass of the Event type.

|field|type|description|
|---|---|---|
|`course`|`Course`|The course that this section is for|
|`id`|`int`|Section ID (Note that courses are not provided ID's by the UCLA Registrar)|
|`sec_no`|`string`|Course number zero-padded such that sec_no is 3 characters long plus a whitespace at the front|
|`term`|`string`|Academic term course information is accurate for|
|`type`|`string`|Section type (lecture, discussion, lab)|
|`enrollable`|`boolean`|Convenience field to see if enrolled < enrolled_max|
|`waitlistable`|`boolean`|Convenience field to see if waitlisted < waitlisted_max|
|`enrolled`|`int`|Number of students enrolled in the section|
|`enrolled_max`|`int`|Maximum capacity of section|
|`waitlisted`|`int`|Number of students that are on the section's waitlist|
|`waitlisted_max`|`int`|Maximum capacity of waitlist|
|`instructors`|`List[string]`|List of instructors for the section|
|`final`|`Final`|An object containing information about the final for the section (Final objects are just renamed subclasses of Event)|
|`restrictions`|`string`|Any restrictions needed to be fulfilled to enroll (Not prerequisites)|
|`webpage`|`string`|A URL to the section's website|
|`grade_type`|`string`|Whether the class is P/NP, Letter Graded, or Not Graded|
|`notes`|`List[string]`|Notes specified by the department or registrar|
|`children`|`List[Section]`|Children sections (e.g Discussion or lab sections for lectures)|
|`last_updated`|`int`|Unix timestamp for which enrolled and waitlisted was accurate|

## Methods

`to_jsons()` Returns a JSON Object encoded string whose structure matches the requirements to request a child section's details

`get_token()` Returns the section's token as a Base64 string (See Course's [Implementation Quirks](https://github.com/nnhien/uclacatalog/wiki/Course#implementation-quirks) for more information)

## Implementation Quirks
For course sections, tokens are used to fetch discussion sections. They follow mostly the same format as their course
counterparts, with one difference:

`XXXXAABBID_DEPTXXXXAABB`

Where `ID` is the value of the section's `id` field

## Example
The model for Lecture 1 of Computer Science 31 in Fall 2020 would be:
|field|value|
|---|---|
|`meet_days`|`[M,W]`|
|`start_time`|`43200.0`|
|`end_time`|`49800.0`|
|`location`|`Online - Recorded`|
|`course`|`<Course Object>`|
|`id`|`187093200`|
|`sec_no`|` 001`|
|`term`|`20F`|
|`type`|`lecture`|
|`enrollable`|`True`|
|`waitlistable`|`False`|
|`enrolled`|`32`|
|`enrolled_max`|`290`|
|`waitlisted`|`0`|
|`waitlisted_max`|`40`|
|`instructors`|`['Smallberg, D.A.']`|
|`final`|`<Final Object>`|
|`restrictions`|`Class: Com Sci, Com Sci&Engr, Com Engr, Undeclared Engr, El Engr, C&S Bio, Ling&Cs, Math of Comp, Cog Sci, Pre C&S Bio, Pre Math of Comp, Pre Cog Sci Majors or Bioinf Minors`|
|`webpage`|`https://ccle.ucla.edu/course/view/20F-COMSCI31-1`|
|`grade_type`|`Letter Grade`|
|`notes`|`['Students who enroll in upper-division courses offered by the Samueli School without completing the requisites are subject to disenrollment after the second class meeting.', 'If necessary, consult with an OASA counselor through MyUCLA Message Center.', 'Some classes may be offered in person, subject to current health and safety guidelines. Classes with in-person instruction offer a section number 19. Enrollment neither guarantees nor precludes attendance at all or some in-person sessions.', 'See https://www.seasoasa.ucla.edu/academic-updates/  for details.', 'For enrollment problems, see http://cs.ucla.edu/classes/enroll/cs31/.  For special textbook information, see http://cs.ucla.edu/classes/enroll/textbook31.html  .', 'There will be two MANDATORY midterm examinations from 6 to 9 p.m. on Thursday, October 29 and Tuesday, November 24, 2020.', 'Seats are held for entering students who enroll through New Student Orientation, beginning July 13, 2020. Any student may enroll beginning September 22, 2020, space permitting.']`|
|`children`|`<List of Section Objects>`|
|`last_updated`|`1595551020`|