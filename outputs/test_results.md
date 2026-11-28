# Sample inputs and outputs (synthetic students)

## 1_unmet_prerequisite
Input:
```json
{
 "program": "Intelligent Systems",
 "semesters_completed": 2,
 "passed_courses": [
  "02-24-00101",
  "02-24-00102",
  "02-24-00103",
  "02-24-00104",
  "02-24-00105",
  "02-24-00106",
  "02-24-00107",
  "02-24-00108",
  "02-24-00109",
  "02-24-00110"
 ],
 "other_credits": 4,
 "cgpa": 2.9,
 "term": "fall",
 "desired_credits": 17,
 "interests": [
  "neural networks",
  "computer vision"
 ],
 "skills": [
  "Python"
 ],
 "goal": "AI engineer",
 "requested_courses": [
  "02-24-03302"
 ]
}
```
Retrieved evidence and decisions:
```
Program: Intelligent Systems | Level 2 | 34 credits earned | term: fall | max load 19 (regular maximum (Article 10))

RECOMMENDED (15 credits)
- 02-24-00203 Numerical Computations (3 cr). Why: compulsory course; study plan semester 3. Eligibility: prerequisites passed: 02-24-00101. Source: course-02-24-00203, PDF pages [16, 18, 22, 25, 28, 31, 34, 39]
    evidence: Course 02-24-00203: Numerical Computations. Credits: 3. Level 2. Prerequisites: 02-24-00101 Linear Algebra. Offered in: Business Analytics (plan, semester 3); College Core (core); Computing and Data Sciences (plan, semester 3); Cybersecurity (plan, semester 3); Healthcare Informatics and Data Analytics (plan, semester 3); Intelligent Systems (plan,
- 02-24-03201 Smart Systems and Computational Intelligence (3 cr). Why: compulsory course; study plan semester 3; among the closest matches to the stated interests. Eligibility: prerequisites passed: 02-24-00109. Source: course-02-24-03201, PDF pages [25, 51]
    evidence: Course 02-24-03201: Smart Systems and Computational Intelligence. Credits: 3. Level 2. Prerequisites: 02-24-00109 Introduction to Artificial Intelligence. Offered in: Intelligent Systems (plan, semester 3).
Intelligent systems and evolutionary algorithms, Computational intelligence, Intelligent behavior and nature-inspired algorithms: Genetic algor
- 02-24-03202 Operations Research (3 cr). Why: compulsory course; study plan semester 3. Eligibility: prerequisites passed: 02-24-00106. Source: course-02-24-03202, PDF pages [25, 51]
    evidence: Course 02-24-03202: Operations Research. Credits: 3. Level 2. Prerequisites: 02-24-00106 Probability and Statistics I. Offered in: Intelligent Systems (plan, semester 3).
Modeling techniques, Linear and integer programming, Introduction to non-linear optimization, Decision theory, Game theory, Queuing models, Markov chains
- 02-24-00201 Probability and Statistics II (3 cr). Why: compulsory course; study plan semester 3. Eligibility: prerequisites passed: 02-24-00106. Source: course-02-24-00201, PDF pages [16, 18, 22, 25, 28, 31, 34, 39]
    evidence: Course 02-24-00201: Probability and Statistics II. Credits: 3. Level 2. Prerequisites: 02-24-00106 Probability and Statistics I. Offered in: Business Analytics (plan, semester 3); College Core (core); Computing and Data Sciences (plan, semester 3); Cybersecurity (plan, semester 3); Healthcare Informatics and Data Analytics (plan, semester 3); Intel
- 02-24-00202 Introduction to Databases (3 cr). Why: compulsory course; study plan semester 3. Eligibility: prerequisites passed: 02-24-00105, 02-24-00108. Source: course-02-24-00202, PDF pages [16, 18, 22, 25, 28, 31, 34, 39]
    ! Table and course description disagree on prerequisites; both were required here.
    evidence: Course 02-24-00202: Introduction to Databases. Credits: 3. Level 2. Prerequisites: 02-24-00105 Programming I. Offered in: Business Analytics (plan, semester 3); College Core (core); Computing and Data Sciences (plan, semester 3); Cybersecurity (plan, semester 3); Healthcare Informatics and Data Analytics (plan, semester 3); Intelligent Systems (pla

REJECTED
- 02-24-03302 Deep Learning: Unmet prerequisite (Article 13): 02-24-03204 Neural Networks. [FICTIONAL sample policy] Level 3 course, student is level 2. Source: course-02-24-03302, PDF pages [26, 51]
- 02-24-03401 AI Platforms: [FICTIONAL sample policy] Level 4 course, student is level 2. Source: course-02-24-03401, PDF pages [27, 52]
- 02-24-03204 Neural Networks: Would exceed the 17-credit load (the load the student asked for). Source: course-02-24-03204, PDF pages [26, 51]
- 02-24-00205 Machine Learning: Would exceed the 17-credit load (the load the student asked for). Source: course-02-24-00205, PDF pages [16, 19, 23, 26, 29, 32, 35, 40]
- 02-24-03305 Computer Vision: [FICTIONAL sample policy] Level 3 course, student is level 2. Source: course-02-24-03305, PDF pages [26, 52]
- 02-24-03407 Visual Recognition: Unmet prerequisite (Article 13): 02-24-03305 Computer Vision. [FICTIONAL sample policy] Level 4 course, student is level 2. Source: course-02-24-03407, PDF pages [27, 53]

RULES APPLIED
- Article 10 (PDF page 9): Credit load in Fall/Spring: minimum 12 credit hours (graduation cases may be excepted with committee proposal and faculty council approval). Maximum 19; may be raised to 21 for students with CGPA of at least 3.333, or for non-struggling students graduating in the final level.
- Article 13 (PDF page 10): A student may not register a course that has a prerequisite until the prerequisite has been passed.
- Article 11 (PDF page 10): Student level by passed credit hours: Level 1 is 0-28, Level 2 is 29-64, Level 3 is 65-98, Level 4 is 99-140.
- Article 12 (PDF page 10): The academic advisor's opinion is advisory, but registration is only approved after the advisor agrees to the student's credit load.

FLAGS
- 2 credits of the desired load are still free.
- Not checked: timetable / time slots (conflicts cannot be checked)
- Not checked: which courses are actually offered this semester (only the recommended plan semester is given)
- Not checked: an explicit minimum level per course (only prerequisites and the plan are given)
- Registration needs the academic advisor's approval (Article 12).
```
LLM explanation:
The recommended courses for your study plan include:

1. **Numerical Computations** - Compulsory course, required for all students.
2. **Smart Systems and Computational Intelligence** - Compulsory course, closely aligned with your stated interests.
3. **Operations Research** - Another compulsory course, essential for your academic journey.

Additionally, you should consider taking:

1. **Probability and Statistics II** - A compulsory course that complements your studies.
2. **Introduction to Databases** - Also a compulsory course, crucial for data management skills.

These courses will provide a solid foundation in mathematics, computer science fundamentals, and database systems, which are fundamental to your field of interest. The total credits for these courses amount to 15, meeting your request without exceeding the maximum allowed credit load.

## 2_over_credit_limit
Input:
```json
{
 "program": "Computing and Data Sciences",
 "semesters_completed": 5,
 "passed_courses": [
  "02-24-00101",
  "02-24-00102",
  "02-24-00103",
  "02-24-00104",
  "02-24-00105",
  "02-24-00106",
  "02-24-00107",
  "02-24-00108",
  "02-24-00109",
  "02-24-00110",
  "02-24-00201",
  "02-24-00202",
  "02-24-00203",
  "02-24-00204",
  "02-24-00205",
  "02-24-00206",
  "02-24-01201",
  "02-24-01202",
  "02-24-01203",
  "02-24-01204",
  "02-24-01301",
  "02-24-01302",
  "02-24-01303"
 ],
 "other_credits": 14,
 "cgpa": 2.5,
 "term": "spring",
 "desired_credits": 24,
 "interests": [
  "data mining",
  "cloud computing"
 ],
 "skills": [
  "SQL"
 ],
 "goal": "data engineer",
 "requested_courses": [
  "02-24-01304",
  "02-24-01305",
  "02-24-01306",
  "02-24-00301",
  "02-24-00303",
  "02-24-00304",
  "02-24-00305",
  "02-24-00306"
 ]
}
```
Retrieved evidence and decisions:
```
Program: Computing and Data Sciences | Level 3 | 83 credits earned | term: spring | max load 19 (regular maximum (Article 10))

RECOMMENDED (18 credits)
- 02-24-01304 Data Computation and Analysis (3 cr). Why: compulsory course; requested by the student; study plan semester 6; among the closest matches to the stated interests. Eligibility: prerequisites passed: 02-24-00205, 02-24-00206. Source: course-02-24-01304, PDF pages [19, 43]
    evidence: Course 02-24-01304: Data Computation and Analysis. Credits: 3. Level 3. Prerequisites: 02-24-00205 Machine Learning, 02-24-00206 Data Mining and Analytics. Offered in: Computing and Data Sciences (plan, semester 6).
Data storage platforms, Data manipulation, Data cleaning, Data analysis, Dimensionality reduction, Numerical methods for machine learn
- 02-24-01306 Computing Intensive Statistical Methods (3 cr). Why: compulsory course; requested by the student; study plan semester 6. Eligibility: prerequisites passed: 02-24-00201. Source: course-02-24-01306, PDF pages [19, 43]
    evidence: Course 02-24-01306: Computing Intensive Statistical Methods. Credits: 3. Level 3. Prerequisites: 02-24-00201 Probability and Statistics II. Offered in: Computing and Data Sciences (plan, semester 6).
Empirical distribution, Estimation of population distribution, General algorithm of bootstrap method, Bootstrap estimates of standard deviation and bi
- 02-24-01305 Survey Methodology (3 cr). Why: compulsory course; requested by the student; study plan semester 6. Eligibility: prerequisites passed: 02-24-00201. Source: course-02-24-01305, PDF pages [19, 43]
    evidence: Course 02-24-01305: Survey Methodology. Credits: 3. Level 3. Prerequisites: 02-24-00201 Probability and Statistics II. Offered in: Computing and Data Sciences (plan, semester 6).
Planning of surveys, Questionnaire construction, Methods of data collection, Fieldwork procedures, Sources of errors, Basic ideas of sampling, Simple random sampling, Stra
- 02-24-00304 Distributed Processing (3 cr). Why: faculty elective course; requested by the student. Eligibility: prerequisites passed: 02-24-00103, 02-24-00108. Source: course-02-24-00304, PDF pages [17, 40]
    evidence: Course 02-24-00304: Distributed Processing. Credits: 3. Level 3. Prerequisites: 02-24-00103 Introduction to Computer Systems, 02-24-00108 Data Structures and Algorithms. Offered in: College Core (elective).
Parallel and distributed systems architecture models, Distributed communication and message passing (Case Studies: sockets, RPC, RMI, MPI), Dis
- 02-24-00301 Software Engineering (3 cr). Why: faculty elective course; requested by the student. Eligibility: prerequisites passed: 02-24-00110. Source: course-02-24-00301, PDF pages [17, 40]
    evidence: Course 02-24-00301: Software Engineering. Credits: 3. Level 3. Prerequisites: 02-24-00110 Programming II. Offered in: College Core (elective).
Concepts of software development, Software life cycle and process models, Software project management, Software tools and environments, Requirements engineering, Data and process modeling, Software design te
- 02-24-00303 Algorithm Design (3 cr). Why: faculty elective course; requested by the student. Eligibility: prerequisites passed: 02-24-00108. Source: course-02-24-00303, PDF pages [17, 40]
    evidence: Course 02-24-00303: Algorithm Design. Credits: 3. Level 3. Prerequisites: 02-24-00108 Data Structures and Algorithms. Offered in: College Core (elective).
Asymptotic notations, Solving recursive relations, Basic analysis measures: Worst and average-case complexity bounds, Amortized analysis, Randomization, Fundamental design strategies: Divide-and-

REJECTED
- 02-24-00305 Mobile Programming: Would exceed the 19-credit load (regular maximum (Article 10)). Source: course-02-24-00305, PDF pages [17, 41]
- 02-24-00306 Web Programming: Would exceed the 19-credit load (regular maximum (Article 10)). Source: course-02-24-00306, PDF pages [17, 41]
- 02-24-01406 Distributed Data Analysis: [FICTIONAL sample policy] Level 4 course, student is level 3. Source: course-02-24-01406, PDF pages [20, 44]
- 02-24-01407 Stream Processing: [FICTIONAL sample policy] Level 4 course, student is level 3. Source: course-02-24-01407, PDF pages [20, 44]
- 02-24-01401 Big Data Analytics: [FICTIONAL sample policy] Level 4 course, student is level 3. Source: course-02-24-01401, PDF pages [20, 43]
- 02-24-01416 Advanced Database Systems: [FICTIONAL sample policy] Level 4 course, student is level 3. Source: course-02-24-01416, PDF pages [21, 45]
- 02-24-01413 Data Compression Techniques: [FICTIONAL sample policy] Level 4 course, student is level 3. Source: course-02-24-01413, PDF pages [21, 45]

RULES APPLIED
- Article 10 (PDF page 9): Credit load in Fall/Spring: minimum 12 credit hours (graduation cases may be excepted with committee proposal and faculty council approval). Maximum 19; may be raised to 21 for students with CGPA of at least 3.333, or for non-struggling students graduating in the final level.
- Article 13 (PDF page 10): A student may not register a course that has a prerequisite until the prerequisite has been passed.
- Article 11 (PDF page 10): Student level by passed credit hours: Level 1 is 0-28, Level 2 is 29-64, Level 3 is 65-98, Level 4 is 99-140.
- Article 12 (PDF page 10): The academic advisor's opinion is advisory, but registration is only approved after the advisor agrees to the student's credit load.

FLAGS
- Requested load of 24 credits exceeds the limit; capped at 19 (regular maximum (Article 10)).
- 1 credits of the desired load are still free.
- Not checked: timetable / time slots (conflicts cannot be checked)
- Not checked: which courses are actually offered this semester (only the recommended plan semester is given)
- Not checked: an explicit minimum level per course (only prerequisites and the plan are given)
- Registration needs the academic advisor's approval (Article 12).
```
LLM explanation:
The recommended courses for your study plan include:

1. **Data Computation and Analysis** - Compulsory course required for the study plan.
2. **Computing Intensive Statistical Methods** - Another compulsory course required for the study plan.
3. **Survey Methodology** - A compulsory course required for the study plan.

These courses cover essential areas of data analysis, statistical methods, and survey methodology that align with your stated interests.

Additionally, you have the option to take one faculty elective course from the following list:
- **Distributed Processing**
- **Software Engineering**
- **Algorithm Design**

Please note that taking more than 19 credits per semester would exceed the regular maximum limit set by the institution's policies.

If you're interested in other courses but they don't meet these criteria, please let me know so we can explore alternative options.

## 3_academic_probation
Input:
```json
{
 "program": "Business Analytics",
 "semesters_completed": 4,
 "passed_courses": [
  "02-24-00101",
  "02-24-00102",
  "02-24-00103",
  "02-24-00104",
  "02-24-00105",
  "02-24-00106",
  "02-24-00107",
  "02-24-00108",
  "02-24-00109",
  "02-24-00110",
  "02-24-00201",
  "02-24-00202",
  "02-24-00203",
  "02-24-02201",
  "02-24-02202"
 ],
 "other_credits": 4,
 "cgpa": 1.8,
 "failed_courses": [
  "02-24-00205"
 ],
 "term": "fall",
 "desired_credits": 18,
 "interests": [
  "business",
  "marketing"
 ],
 "skills": [
  "Excel"
 ],
 "goal": "business analyst",
 "requested_courses": []
}
```
Retrieved evidence and decisions:
```
Program: Business Analytics | Level 2 | 49 credits earned | term: fall | max load 12 (academic probation (Articles 10, 19))

RECOMMENDED (12 credits)
- 02-24-00205 Machine Learning (3 cr). Why: compulsory course; must be repeated (Article 18); study plan semester 4. Eligibility: prerequisites passed: 02-24-00109. Source: course-02-24-00205, PDF pages [16, 19, 23, 26, 29, 32, 35, 40]
    ! Study plan places it in semester 4 (other term); confirm it is offered.
    evidence: Course 02-24-00205: Machine Learning. Credits: 3. Level 2. Prerequisites: 02-24-00109 Introduction to Artificial Intelligence. Offered in: Business Analytics (plan, semester 4); College Core (core); Computing and Data Sciences (plan, semester 4); Cybersecurity (plan, semester 4); Healthcare Informatics and Data Analytics (plan, semester 4); Intelli
- 02-24-02204 Financial Planning and Analysis (3 cr). Why: compulsory course; study plan semester 4; among the closest matches to the stated interests. Eligibility: prerequisites passed: 02-24-02201. Source: course-02-24-02204, PDF pages [23, 46]
    ! Table and course description disagree on prerequisites; both were required here.
    ! Study plan places it in semester 4 (other term); confirm it is offered.
    evidence: Course 02-24-02204: Financial Planning and Analysis. Credits: 3. Level 2. Prerequisites: 02-24-02201 Introduction to Business. Offered in: Business Analytics (plan, semester 4).
The course covers the concepts of cash flows, fund flow statements and the numerous financial ratios explained through cases and examples.
WARNING: the bylaw is inconsisten
- 02-24-02203 System Analysis & Design (3 cr). Why: compulsory course; study plan semester 4; description mentions: business. Eligibility: prerequisites passed: 02-24-00202. Source: course-02-24-02203, PDF pages [23, 46]
    ! Study plan places it in semester 4 (other term); confirm it is offered.
    evidence: Course 02-24-02203: System Analysis & Design. Credits: 3. Level 2. Prerequisites: 02-24-00202 Introduction to Databases. Offered in: Business Analytics (plan, semester 4).
This course deal with planning the development of information systems through understanding and specifying in detail what a system should do and how the components of the system 
- 02-24-00206 Data Mining and Analytics (3 cr). Why: compulsory course; study plan semester 4. Eligibility: prerequisites passed: 02-24-00201. Source: course-02-24-00206, PDF pages [16, 19, 23, 26, 29, 32, 35, 40]
    ! Study plan places it in semester 4 (other term); confirm it is offered.
    evidence: Course 02-24-00206: Data Mining and Analytics. Credits: 3. Level 2. Prerequisites: 02-24-00201 Probability and Statistics II. Offered in: Business Analytics (plan, semester 4); College Core (core); Computing and Data Sciences (plan, semester 4); Cybersecurity (plan, semester 4); Healthcare Informatics and Data Analytics (plan, semester 4); Intellig

REJECTED
- 02-24-02302 Quantitative Analysis: [FICTIONAL sample policy] Level 3 course, student is level 2. Source: course-02-24-02302, PDF pages [23, 47]
- 02-24-02303 Data Warehousing & Business Intelligence: [FICTIONAL sample policy] Level 3 course, student is level 2. Source: course-02-24-02303, PDF pages [23, 47]
- 02-24-02301 Business Process Modeling and Integration: Unmet prerequisite (Article 13): 02-24-02203 System Analysis & Design. [FICTIONAL sample policy] Level 3 course, student is level 2. Source: course-02-24-02301, PDF pages [23, 46]
- 02-24-02306 Data Driven Marketing: Unmet prerequisite (Article 13): 02-24-00206 Data Mining and Analytics. [FICTIONAL sample policy] Level 3 course, student is level 2. Source: course-02-24-02306, PDF pages [23, 47]
- 02-24-02305 Enterprise Information Systems: Unmet prerequisite (Article 13): 02-24-02301 Business Process Modeling and Integration. [FICTIONAL sample policy] Level 3 course, student is level 2. Source: course-02-24-02305, PDF pages [23, 47]

RULES APPLIED
- Article 10 (PDF page 9): A struggling (academic probation) student may not register more than 12 credit hours in Fall or Spring.
- Article 13 (PDF page 10): A student may not register a course that has a prerequisite until the prerequisite has been passed.
- Article 11 (PDF page 10): Student level by passed credit hours: Level 1 is 0-28, Level 2 is 29-64, Level 3 is 65-98, Level 4 is 99-140.
- Article 12 (PDF page 10): The academic advisor's opinion is advisory, but registration is only approved after the advisor agrees to the student's credit load.

FLAGS
- Requested load of 18 credits exceeds the limit; capped at 12 (academic probation (Articles 10, 19)).
- Not checked: timetable / time slots (conflicts cannot be checked)
- Not checked: which courses are actually offered this semester (only the recommended plan semester is given)
- Not checked: an explicit minimum level per course (only prerequisites and the plan are given)
- Registration needs the academic advisor's approval (Article 12).
```
LLM explanation:
The recommended courses for your study plan include Machine Learning (semester 4), Financial Planning and Analysis (semester 4), and System Analysis & Design (semester 4). These courses align with your stated interests and are compulsory requirements. Additionally, you should consider taking Data Mining and Analytics (semester 4) as it also fits within the scope of business studies.

For the rejected courses:
- Quantitative Analysis (Level 3, but student is at Level 2)
- Data Warehousing & Business Intelligence (Level 3, but student is at Level 2)
- Business Process Modeling and Integration (Unmet prerequisite due to missing System Analysis & Design)
- Data Driven Marketing (Unmet prerequisite due to missing Data Mining and Analytics)

These courses have been excluded because they either require prerequisites that cannot be met by your current level or are at a higher level than what you're currently enrolled in. It's important to focus on completing the mandatory courses first before moving onto more advanced topics.

## 4_high_cgpa_extended_load
Input:
```json
{
 "program": "Cybersecurity",
 "semesters_completed": 4,
 "passed_courses": [
  "02-24-00101",
  "02-24-00102",
  "02-24-00103",
  "02-24-00104",
  "02-24-00105",
  "02-24-00106",
  "02-24-00107",
  "02-24-00108",
  "02-24-00109",
  "02-24-00110",
  "02-24-00201",
  "02-24-00202",
  "02-24-00203",
  "02-24-00204",
  "02-24-00205",
  "02-24-00206",
  "02-24-00307",
  "02-24-06201",
  "02-24-06202",
  "02-24-06203"
 ],
 "other_credits": 8,
 "cgpa": 3.6,
 "term": "fall",
 "desired_credits": 21,
 "interests": [
  "network security",
  "software security"
 ],
 "skills": [
  "C",
  "Linux"
 ],
 "goal": "security engineer",
 "requested_courses": []
}
```
Retrieved evidence and decisions:
```
Program: Cybersecurity | Level 3 | 68 credits earned | term: fall | max load 21 (CGPA of at least 3.333 (Article 10))

RECOMMENDED (21 credits)
- 02-24-06303 Secure Software Development (3 cr). Why: compulsory course; study plan semester 5; among the closest matches to the stated interests. Eligibility: prerequisites passed: 02-24-00110, 02-24-06201. Source: course-02-24-06303, PDF pages [35, 65]
    evidence: Course 02-24-06303: Secure Software Development. Credits: 3. Level 3. Prerequisites: 02-24-00110 Programming II, 02-24-06201 Introduction to Cybersecurity. Offered in: Cybersecurity (plan, semester 5).
Fundamental design principles including least privilege, open design, and abstraction, Security specification requirements and their role in design,
- 02-24-00308 Computer Networks (3 cr). Why: compulsory course; study plan semester 5; among the closest matches to the stated interests. Eligibility: prerequisites passed: 02-24-00103, 02-24-00105. Source: course-02-24-00308, PDF pages [17, 35, 41, 64]
    ! The bylaw lists a prerequisite that does not exist (02-24-00605); ask the advisor.
    ! Table and course description disagree on prerequisites; both were required here.
    evidence: Course 02-24-00308: Computer Networks. Credits: 3. Level 3. Prerequisites: 02-24-00103 Introduction to Computer Systems, 02-24-00105 Programming I. Offered in: College Core (elective); Cybersecurity (plan, semester 5).
Introduction to network architecture, layering, and protocols, Principles of network applications and application layer protocols e
- 02-24-06302 Operating Systems Security (3 cr). Why: compulsory course; study plan semester 5; among the closest matches to the stated interests. Eligibility: prerequisites passed: 02-24-00307, 02-24-06201. Source: course-02-24-06302, PDF pages [35, 64]
    evidence: Course 02-24-06302: Operating Systems Security. Credits: 3. Level 3. Prerequisites: 02-24-00307 Operating Systems, 02-24-06201 Introduction to Cybersecurity. Offered in: Cybersecurity (plan, semester 5).
Introduction to Operating Systems Security, File system security, Access control mechanisms, memory protections, Interprocess communication vulner
- 02-24-06306 Information Security Management (3 cr). Why: compulsory course; study plan semester 6; among the closest matches to the stated interests. Eligibility: prerequisites passed: 02-24-00202, 02-24-06201. Source: course-02-24-06306, PDF pages [35, 65]
    ! Study plan places it in semester 6 (other term); confirm it is offered.
    evidence: Course 02-24-06306: Information Security Management. Credits: 3. Level 3. Prerequisites: 02-24-00202 Introduction to Databases, 02-24-06201 Introduction to Cybersecurity. Offered in: Cybersecurity (plan, semester 6).
Overview of current information security management standards and practices, Basic micro and macro theory of information security, In
- 02-24-06305 Data Integrity and Authentication (3 cr). Why: compulsory course; study plan semester 6. Eligibility: prerequisites passed: 02-24-00202, 02-24-06203. Source: course-02-24-06305, PDF pages [35, 65]
    ! Study plan places it in semester 6 (other term); confirm it is offered.
    evidence: Course 02-24-06305: Data Integrity and Authentication. Credits: 3. Level 3. Prerequisites: 02-24-00202 Introduction to Databases, 02-24-06203 Cryptography. Offered in: Cybersecurity (plan, semester 6).
Concepts of authentication and authorization, Authentication techniques and their strengths and weaknesses, Password attack techniques, Password sto
- 02-24-00301 Software Engineering (3 cr). Why: faculty elective course; among the closest matches to the stated interests. Eligibility: prerequisites passed: 02-24-00110. Source: course-02-24-00301, PDF pages [17, 40]
    evidence: Course 02-24-00301: Software Engineering. Credits: 3. Level 3. Prerequisites: 02-24-00110 Programming II. Offered in: College Core (elective).
Concepts of software development, Software life cycle and process models, Software project management, Software tools and environments, Requirements engineering, Data and process modeling, Software design te
- 02-24-00304 Distributed Processing (3 cr). Why: faculty elective course. Eligibility: prerequisites passed: 02-24-00103, 02-24-00108. Source: course-02-24-00304, PDF pages [17, 40]
    evidence: Course 02-24-00304: Distributed Processing. Credits: 3. Level 3. Prerequisites: 02-24-00103 Introduction to Computer Systems, 02-24-00108 Data Structures and Algorithms. Offered in: College Core (elective).
Parallel and distributed systems architecture models, Distributed communication and message passing (Case Studies: sockets, RPC, RMI, MPI), Dis

REJECTED
- 02-24-06401 Social Network Computing: Unmet prerequisite (Article 13): 02-24-00308 Computer Networks. [FICTIONAL sample policy] Level 4 course, student is level 3. Source: course-02-24-06401, PDF pages [36, 65]
- 02-24-06304 Computer and Network Security: Unmet prerequisite (Article 13): 02-24-00308 Computer Networks. Source: course-02-24-06304, PDF pages [35, 65]
- 02-24-06407 Law and Cybersecurity: [FICTIONAL sample policy] Level 4 course, student is level 3. Source: course-02-24-06407, PDF pages [36, 66]
- 02-24-06411 Software Security Engineering: Unmet prerequisite (Article 13): 02-24-00301 Software Engineering, 02-24-06303 Secure Software Development. [FICTIONAL sample policy] Level 4 course, student is level 3. Source: course-02-24-06411, PDF pages [37, 66]

RULES APPLIED
- Article 10 (PDF page 9): Credit load in Fall/Spring: minimum 12 credit hours (graduation cases may be excepted with committee proposal and faculty council approval). Maximum 19; may be raised to 21 for students with CGPA of at least 3.333, or for non-struggling students graduating in the final level.
- Article 13 (PDF page 10): A student may not register a course that has a prerequisite until the prerequisite has been passed.
- Article 11 (PDF page 10): Student level by passed credit hours: Level 1 is 0-28, Level 2 is 29-64, Level 3 is 65-98, Level 4 is 99-140.
- Article 12 (PDF page 10): The academic advisor's opinion is advisory, but registration is only approved after the advisor agrees to the student's credit load.

FLAGS
- Not checked: timetable / time slots (conflicts cannot be checked)
- Not checked: which courses are actually offered this semester (only the recommended plan semester is given)
- Not checked: an explicit minimum level per course (only prerequisites and the plan are given)
- Registration needs the academic advisor's approval (Article 12).
```
LLM explanation:
The recommended courses for your study plan include:

1. **Secure Software Development** - Compulsory course, required for semester 5.
2. **Computer Networks** - Another compulsory course, also required for semester 5.
3. **Operating Systems Security** - A compulsory course for semester 5.
4. **Information Security Management** - Required for semester 6.
5. **Data Integrity and Authentication** - Also required for semester 6.

These courses align closely with your stated interests in software development and security. Additionally, you have the option to take two faculty electives: **Software Engineering** and **Distributed Processing**, which can further enhance your skills in these areas.

Please note that there are some rejected courses due to prerequisites or levels of education that exceed your current capabilities as per the fictional sample policy. These include:
- **Social Network Computing**
- **Computer and Network Security**
- **Law and Cybersecurity**

It's important to review these policies carefully before enrolling in any courses.

## 5_summer_limit
Input:
```json
{
 "program": "Media Analytics",
 "semesters_completed": 4,
 "passed_courses": [
  "02-24-00101",
  "02-24-00102",
  "02-24-00103",
  "02-24-00104",
  "02-24-00105",
  "02-24-00106",
  "02-24-00107",
  "02-24-00108",
  "02-24-00109",
  "02-24-00110",
  "02-24-00201",
  "02-24-00202",
  "02-24-00203",
  "02-24-00204",
  "02-24-00205",
  "02-24-00206",
  "02-24-04201",
  "02-24-04202",
  "02-24-04203",
  "02-24-04204"
 ],
 "other_credits": 8,
 "cgpa": 3.0,
 "term": "summer",
 "desired_credits": 12,
 "interests": [
  "video production",
  "journalism"
 ],
 "skills": [
  "video editing"
 ],
 "goal": "digital media producer",
 "requested_courses": [
  "02-24-04205",
  "02-24-04301",
  "02-24-04302",
  "02-24-04303"
 ]
}
```
Retrieved evidence and decisions:
```
Program: Media Analytics | Level 3 | 68 credits earned | term: summer | max load 9 (summer maximum (Article 10))

RECOMMENDED (8 credits)
- 02-24-04205 Field Training I (2 cr). Why: compulsory course; requested by the student. Eligibility: no prerequisites. Source: course-02-24-04205, PDF pages [29]
    evidence: Course 02-24-04205: Field Training I. Credits: 2. Level 2. Prerequisites: none. Offered in: Media Analytics (plan, semester summer).

- 02-24-04301 Image Processing (3 cr). Why: compulsory course; requested by the student; study plan semester 5; among the closest matches to the stated interests. Eligibility: prerequisites passed: 02-24-00101, 02-24-00203. Source: course-02-24-04301, PDF pages [29, 55]
    ! The bylaw does not say whether this course runs in summer.
    evidence: Course 02-24-04301: Image Processing. Credits: 3. Level 3. Prerequisites: 02-24-00101 Linear Algebra, 02-24-00203 Numerical Computations. Offered in: Media Analytics (plan, semester 5).
This course focuses on the theory and algorithms underlying a range of tasks including acquisition and formation, enhancement, segmentation, and representation. The
- 02-24-04302 Web Design and Search-Engine Optimization (3 cr). Why: compulsory course; requested by the student; study plan semester 5; among the closest matches to the stated interests. Eligibility: prerequisites passed: 02-24-00101, 02-24-00105. Source: course-02-24-04302, PDF pages [29, 56]
    ! Table and course description disagree on prerequisites; both were required here.
    ! The bylaw does not say whether this course runs in summer.
    evidence: Course 02-24-04302: Web Design and Search-Engine Optimization. Credits: 3. Level 3. Prerequisites: 02-24-00105 Programming I. Offered in: Media Analytics (plan, semester 5).
This course will teach you to optimize website content for the best possible search engine ranking. You'll learn the theory behind Google search and other search engine algorit

REJECTED
- 02-24-04303 Computer Audio: Would exceed the 9-credit load (summer maximum (Article 10)). Source: course-02-24-04303, PDF pages [29, 56]
- 02-24-04306 Media Processing: Unmet prerequisite (Article 13): 02-24-04301 Image Processing, 02-24-04303 Computer Audio. Source: course-02-24-04306, PDF pages [29, 56]
- 02-24-04402 Digital Broadcasting: [FICTIONAL sample policy] Level 4 course, student is level 3. Source: course-02-24-04402, PDF pages [30, 57]
- 02-24-04406 Multimedia Analytics: Unmet prerequisite (Article 13): 02-24-04306 Media Processing. [FICTIONAL sample policy] Level 4 course, student is level 3. Source: course-02-24-04406, PDF pages [30, 58]
- 02-24-04410 Online Journalism: [FICTIONAL sample policy] Level 4 course, student is level 3. Source: course-02-24-04410, PDF pages [30, 58]
- 02-24-04411 Computational Photography: Unmet prerequisite (Article 13): 02-24-04301 Image Processing. [FICTIONAL sample policy] Level 4 course, student is level 3. Source: course-02-24-04411, PDF pages [30, 58, 59]
- 02-24-04415 Digital Media Forensics: [FICTIONAL sample policy] Level 4 course, student is level 3. Source: course-02-24-04415, PDF pages [30, 59]

RULES APPLIED
- Article 10 (PDF page 9): Maximum credit load in the summer semester is 9 credit hours.
- Article 13 (PDF page 10): A student may not register a course that has a prerequisite until the prerequisite has been passed.
- Article 11 (PDF page 10): Student level by passed credit hours: Level 1 is 0-28, Level 2 is 29-64, Level 3 is 65-98, Level 4 is 99-140.
- Article 12 (PDF page 10): The academic advisor's opinion is advisory, but registration is only approved after the advisor agrees to the student's credit load.

FLAGS
- Requested load of 12 credits exceeds the limit; capped at 9 (summer maximum (Article 10)).
- 1 credits of the desired load are still free.
- Not checked: timetable / time slots (conflicts cannot be checked)
- Not checked: which courses are actually offered this semester (only the recommended plan semester is given)
- Not checked: an explicit minimum level per course (only prerequisites and the plan are given)
- Registration needs the academic advisor's approval (Article 12).
```
LLM explanation:
The recommended courses for your summer program include:

1. **Field Training I** - This compulsory course is required as per the student's request.
2. **Image Processing** - A compulsory course that aligns closely with the student's stated interests, offered in the same semester.
3. **Web Design and Search-Engine Optimization** - Another compulsory course aligned with the student’s interests, also scheduled for the same semester.

These three courses total 8 credits, meeting the minimum requirement of 9 credits without exceeding it. The rejected courses were either unsuitable due to prerequisites, exceeded credit limits, or were fictional examples within the given policy framework.

## 6_new_student_missing_data
Input:
```json
{
 "program": "Intelligent Systems",
 "semesters_completed": 0,
 "passed_courses": [],
 "other_credits": 0,
 "cgpa": null,
 "term": "fall",
 "desired_credits": 17,
 "interests": [
  "artificial intelligence"
 ],
 "skills": [
  "basic programming"
 ],
 "goal": "not decided",
 "requested_courses": [
  "02-24-00205",
  "02-24-99999"
 ]
}
```
Retrieved evidence and decisions:
```
Program: Intelligent Systems | Level 1 | 0 credits earned | term: fall | max load 19 (regular maximum (Article 10))

RECOMMENDED (15 credits)
- 02-24-00105 Programming I (3 cr). Why: compulsory course; study plan semester 1; among the closest matches to the stated interests. Eligibility: no prerequisites. Source: course-02-24-00105, PDF pages [16, 18, 22, 25, 28, 31, 34, 38]
    evidence: Course 02-24-00105: Programming I. Credits: 3. Level 1. Prerequisites: none. Offered in: Business Analytics (plan, semester 1); College Core (core); Computing and Data Sciences (plan, semester 1); Cybersecurity (plan, semester 1); Healthcare Informatics and Data Analytics (plan, semester 1); Intelligent Systems (plan, semester 1); Media Analytics (
- 02-24-00102 Calculus (3 cr). Why: compulsory course; study plan semester 1. Eligibility: no prerequisites. Source: course-02-24-00102, PDF pages [16, 18, 22, 25, 28, 31, 34, 38]
    evidence: Course 02-24-00102: Calculus. Credits: 3. Level 1. Prerequisites: none. Offered in: Business Analytics (plan, semester 1); College Core (core); Computing and Data Sciences (plan, semester 1); Cybersecurity (plan, semester 1); Healthcare Informatics and Data Analytics (plan, semester 1); Intelligent Systems (plan, semester 1); Media Analytics (plan,
- 02-24-00103 Introduction to Computer Systems (3 cr). Why: compulsory course; study plan semester 1. Eligibility: no prerequisites. Source: course-02-24-00103, PDF pages [16, 18, 22, 25, 28, 31, 34, 38]
    evidence: Course 02-24-00103: Introduction to Computer Systems. Credits: 3. Level 1. Prerequisites: none. Offered in: Business Analytics (plan, semester 1); College Core (core); Computing and Data Sciences (plan, semester 1); Cybersecurity (plan, semester 1); Healthcare Informatics and Data Analytics (plan, semester 1); Intelligent Systems (plan, semester 1)
- 02-24-00101 Linear Algebra (3 cr). Why: compulsory course; study plan semester 1. Eligibility: no prerequisites. Source: course-02-24-00101, PDF pages [16, 18, 22, 25, 28, 31, 34, 38]
    evidence: Course 02-24-00101: Linear Algebra. Credits: 3. Level 1. Prerequisites: none. Offered in: Business Analytics (plan, semester 1); College Core (core); Computing and Data Sciences (plan, semester 1); Cybersecurity (plan, semester 1); Healthcare Informatics and Data Analytics (plan, semester 1); Intelligent Systems (plan, semester 1); Media Analytics 
- 02-24-00104 Introduction to Data Sciences (3 cr). Why: compulsory course; study plan semester 1. Eligibility: no prerequisites. Source: course-02-24-00104, PDF pages [16, 18, 22, 25, 28, 31, 34, 38]
    evidence: Course 02-24-00104: Introduction to Data Sciences. Credits: 3. Level 1. Prerequisites: none. Offered in: Business Analytics (plan, semester 1); College Core (core); Computing and Data Sciences (plan, semester 1); Cybersecurity (plan, semester 1); Healthcare Informatics and Data Analytics (plan, semester 1); Intelligent Systems (plan, semester 1); M

REJECTED
- 02-24-99999 unknown: 02-24-99999 is not in the knowledge base; it cannot be verified.
- 02-24-00205 Machine Learning: Unmet prerequisite (Article 13): 02-24-00109 Introduction to Artificial Intelligence. [FICTIONAL sample policy] Level 2 course, student is level 1. Source: course-02-24-00205, PDF pages [16, 19, 23, 26, 29, 32, 35, 40]
- 02-24-03201 Smart Systems and Computational Intelligence: Unmet prerequisite (Article 13): 02-24-00109 Introduction to Artificial Intelligence. [FICTIONAL sample policy] Level 2 course, student is level 1. Source: course-02-24-03201, PDF pages [25, 51]
- 02-24-03301 Intelligent Programming: Unmet prerequisite (Article 13): 02-24-00105 Programming I, 02-24-00109 Introduction to Artificial Intelligence. [FICTIONAL sample policy] Level 3 course, student is level 1. Source: course-02-24-03301, PDF pages [26, 51]
- 02-24-03401 AI Platforms: Unmet prerequisite (Article 13): 02-24-00109 Introduction to Artificial Intelligence. [FICTIONAL sample policy] Level 4 course, student is level 1. Source: course-02-24-03401, PDF pages [27, 52]
- 02-24-00109 Introduction to Artificial Intelligence: Unmet prerequisite (Article 13): 02-24-00103 Introduction to Computer Systems. Source: course-02-24-00109, PDF pages [16, 18, 22, 25, 28, 31, 34, 39]
- 02-24-03204 Neural Networks: Unmet prerequisite (Article 13): 02-24-00109 Introduction to Artificial Intelligence. [FICTIONAL sample policy] Level 2 course, student is level 1. Source: course-02-24-03204, PDF pages [26, 51]

RULES APPLIED
- Article 10 (PDF page 9): Credit load in Fall/Spring: minimum 12 credit hours (graduation cases may be excepted with committee proposal and faculty council approval). Maximum 19; may be raised to 21 for students with CGPA of at least 3.333, or for non-struggling students graduating in the final level.
- Article 13 (PDF page 10): A student may not register a course that has a prerequisite until the prerequisite has been passed.
- Article 11 (PDF page 10): Student level by passed credit hours: Level 1 is 0-28, Level 2 is 29-64, Level 3 is 65-98, Level 4 is 99-140.
- Article 12 (PDF page 10): The academic advisor's opinion is advisory, but registration is only approved after the advisor agrees to the student's credit load.

FLAGS
- 2 credits of the desired load are still free.
- Not checked: timetable / time slots (conflicts cannot be checked)
- Not checked: which courses are actually offered this semester (only the recommended plan semester is given)
- Not checked: an explicit minimum level per course (only prerequisites and the plan are given)
- Registration needs the academic advisor's approval (Article 12).
```
LLM explanation:
The recommended courses for your study plan include:

1. **Programming I** - This compulsory course will help you build foundational programming skills.
2. **Calculus** - Essential for understanding mathematical concepts that are crucial in many fields of science and engineering.
3. **Introduction to Computer Systems** - A compulsory course that provides an overview of computer hardware and software fundamentals.

These courses cover essential areas such as mathematics, computing basics, and systems theory which are fundamental to your academic journey.

Additionally, consider taking **Linear Algebra**, another compulsory course, as it's important for various scientific and technical applications.

Remember, these recommendations are based on the information provided and may vary depending on other factors like prerequisites and personal interest. It’s advisable to consult with your advisor for personalized advice.