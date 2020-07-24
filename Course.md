Model containing information for courses

|field|type|desc|
|---|---|---|
`subj_area`|`string`|A legal subject area as specified in api.py
`ctlg_no`|`string`|The integer component of a catalog number
`seq_no`|`string`|If course is part of a sequence (e.g MATH31A/B, A and B are sequence numbers), contains the sequence number
`title`|`string`|Title of the course
`desc`|`string`|Description for the course
`units`|`string`|Number of units yielded by the course
`is_concurrent`|`boolean`|Whether or not the course yields concurrent credits (see https://www.registrar.ucla.edu/Academics/Course-Descriptions/Course-Numbering-and-Description-Guide)
`is_multi_listed`|`boolean`|Whether or not the course is offered jointly with another department (see https://www.registrar.ucla.edu/Academics/Course-Descriptions/Course-Numbering-and-Description-Guide)

## Methods
    The schedule of classes backend requires a query with a JSON Object to request the sections of a course

    The JSON Object takes the form of:

    {
        "Term": XXQ, // Where XX is the last two digits of the academic year and Q is the quarter (S for spring, W for winter, 
                     // F for fall, 1 for Summer session.)
        "SubjectAreaCode": self.subj_area,
        "CatalogNumber": XXXXAABB, // See token specification
        "IsRoot": true/false, // true if requesting lecture sections, false if requesting discussion sections

        // For the next three, the values are always the same for fetching top level sections
        "SessionGroup": "%",
        "ClassNumber": "%",
        "SequenceNumber": null,
        
        "Path": DEPTAABB, // See token specification
        "MultiListedClassFlag": "y/n" // Depends on the value of self.is_multi_listed
        "Token": get_token() // See below for token format
    }
`to_jsons(term: str) -> str`: Returns a JSON Object whose structure matches above

    The schedule of classes backend requires a token to request the sections of a course

    A course's token is a Base64 encoded string that takes the form:

        XXXXAABBDEPTXXXXAABB
    
    Where:
    - XXXX is the catalog number, zero-padded so it's 4 digits wide
    - AA is the sequence number 
        (if the sequence number is one digit, the second character is ' ')
        (if there is no sequence number, the characters are '  ', except at the end of the string, in which case it's an empty string)
    - BB are any course numbering conventions, following the same rules specified in catalogparser.py 
        (if the course numbering convention is one digit, the second character is ' ')
        (if there are no course number conventions, the characters are '  ', except at the end of the string, in which case it's an empty string)
    - DEPT is the subject area code without spaces
    
    A may be a two digit code if and only if B is not a two digit code, and vice versa. The number of characters between XXXX and DEPT
    must always be 4.

    For example, the unencoded token for Computer Science M151B is
        0151B M COMSCI0151BM 

`get_token()`: Returns the course's token as a Base64 string

## Example
The model for Computer Science M171L would be:
|field|value|
|---|---|
`subj_area`|`COM SCI`
`ctlg_no`|`171`
`seq_no`|`L`
`title`|`Data Communication Systems Laboratory`
`desc`|`(Same as Electrical and Computer Engineering M171L.) Laboratory, four to eight hours; outside study, two to four hours. Recommended preparation: course M152A. Limited to seniors. Not open to students with credit for course M117. Interpretation of analog-signaling aspects of digital systems and data communications through experience in using contemporary test instruments to generate and display signals in relevant laboratory setups. Use of oscilloscopes, pulse and function generators, baseband spectrum analyzers, desktop computers, terminals, modems, PCs, and workstations in experiments on pulse transmission impairments, waveforms and their spectra, modem and terminal characteristics, and interfaces. Letter grading.`
`units`|`2.0 to 4.0`
`is_concurrent`|`false`
`is_multi_listed`|`true`