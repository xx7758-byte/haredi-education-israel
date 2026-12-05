# Haredi education in Israel at the institution level, 2005-2027

An open dataset covering every educational institution under Haredi (ultra-Orthodox) supervision in Israel: schools, Talmud Torah schools, yeshivot ketanot, seminaries and kindergartens. One row per institution and school year, from 2004/05 to 2026/27. Built from Israel Ministry of Education administrative data, with a classification of schools by Haredi stream (Lithuanian, Hasidic, Sephardi, Chabad and others).

עברית: ראו `README_he.md`.

## Who it is for
Researchers, journalists and policy analysts who need an exact figure on Haredi education: how many students, how many schools, under which legal status (exempt, recognised unofficial, state Haredi, unique cultural), in which stream, city and year.

## Files
- `institutions_panel.csv` (in `institutions_panel.zip`): main file. One row per institution and school year (140,255 rows, 47 variables).
- `students_by_grade.csv` (in `students_by_grade.zip`): students and classes by grade and class type.
- `teachers.csv` (in `teachers_and_budget.zip`): teaching staff by gender and stage.
- `budget_hours.csv`, `budget_payments.csv` (in `teachers_and_budget.zip`): budget allocations (from 2014).
- `school_staff_budget.csv` (in `school_staff_budget.zip`): teaching staff, classes and recorded budget by school and year, with derived ratios (added in v5). Variables in `codebook_school_staff_budget.csv`.
- `symbol_changes_schools.csv`: candidate and verified links between institution symbols.
- `school_gender.csv`: school gender (boys, girls, mixed) from the Ministry institutions registry.
- `students_by_gender.csv`: number of boys and girls in each school in each year, 2004/05 to 2026/27, from the Ministry Mabat Rachav system.
- `codebook.xlsx`: variable definitions in English and Hebrew, with value labels.
- `key_facts.csv`, `key_facts_en.txt`, `key_facts_he.txt`, `key_facts_he.pdf`, `key_facts_en.pdf`: key facts as ready-to-quote sentences.
- `summary_tables.xlsx`: bilingual summary tables.
- `time_series.csv`: yearly series from 2004/05 to 2026/27 by level, legal status, stream, gender, district and locality, with counts and shares of schools and of students.
- `notes_on_breaks.csv`: notes explaining series breaks and unusual changes between years.
- `charts.zip`: charts in English and Hebrew (PNG).
- `code.zip`: scripts that reproduce the panel from the source workbooks.

## Notes for users
- Years are indexed by the ending calendar year of the school year (2026 = 2025/26). 2027 is provisional.
- For student counts use `students_grade_sheet`. For active institutions use `active_haredi == 1`.
- Schools only: `core_frame == 'school'`. Kindergartens: `core_frame == 'kindergarten'`.
- Level: primary is grades 1 to 8, secondary is grades 9 to 14, computed from the grade file.
- `legal_status`: recognised unofficial (mukar she'eino rishmi), exempt (ptor), official (state Haredi, mamlachti Haredi), unique cultural (tarbuti yichudi).

## How stream was coded
`stream` classifies schools by who operates and controls them, not by the origin of their students. Students from several streams often study in the same school. The author coded all schools. A second coder independently and blindly classified 1,034 schools, 39% of the classified schools (Cohen's kappa = 0.882), and disagreements were resolved jointly. `operator_stream` gives, for special-education and outreach schools, the stream of the network or owner that operates them.

## Share of schools and share of students
Two researchers can reach different figures on the same question because one counts schools and the other counts students, or because one divides by all students and the other by boys' primary students only. Every key fact here therefore states year, gender, level, the share of schools and the share of students. Example for 2025/26: exempt institutions enrol 42.4% of primary students in boys' schools, 20.8% of all Haredi primary students, and 14.8% of all students in Haredi schools.

## Teaching staff, classes and budget by school (added in v5)
`school_staff_budget.csv`: one row per active Haredi school and school year (32,992 rows), built from the panel and from `teachers.csv`, `budget_hours.csv` and `budget_payments.csv`. Each row has students, classes, students per class, teaching staff, students per staff member, the budget components and the total recorded budget.

Notes for users:
- Teaching staff is a headcount of ID numbers, not full-time equivalents. In the Ministry export the institution total is repeated on every gender and stage row of `teachers.csv`, so the gender and stage split there is not a real breakdown. `school_staff_budget.csv` keeps one value per school and year.
- The Ministry reports teaching staff only for recognised unofficial and official (state Haredi) schools. Exempt and unique cultural schools have no teaching staff data.
- Budget data cover 2013/14 to 2024/25. Amounts are nominal ILS. `other_payments_ils` equals the sum of the payment groups in `budget_payments.csv`, so the total is teaching hours cost plus standard hours cost plus other payments.
- In school networks (Independent Education, Maayan HaChinuch HaTorani) part of the funding is paid to the network and is not recorded at school level. Budget per student should therefore not be compared between network schools and other schools, or between groups whose share of network schools differs.

## Limitations
- The data cover institutions that report to the Ministry of Education.
- School gender is not part of the main panel and is supplied as a companion file. It comes from the Ministry institutions registry. For schools not in the registry, mostly closed schools, it follows the school's counts of boys and girls in the Mabat Rachav system (95% or more of one gender, otherwise mixed). The number of boys and girls in each school in each year is supplied in `students_by_gender.csv`.
- Kindergarten counts have a series break in 2015/16.
- The unique cultural status exists from 2007/08.
- 2027 is provisional.

## Source and credit
Source data: Israel Ministry of Education, institution files from the public information systems Mabat Rachav and Shkifut BaChinuch (infocenter.education.gov.il), retrieved 25 November 2026. Boys and girls in each school: Mabat Rachav, retrieved 3 December 2026. Coordinates and school gender: Ministry of Education resources on data.gov.il (2055063b-93e8-4d6a-b2c5-c253d18c0cf6 and 5c5d6bb0-755d-470d-84b6-d7dd3135ba9c). The harmonisation, the symbol links and the stream classification are the author's work.

## Licence
CC BY 4.0.

## How to cite
Erlanger, C. (2026). Haredi education in Israel at the institution level, 2005-2027: an administrative panel dataset [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24570945

This DOI always resolves to the latest version.

## Contact
Chajim Erlanger, Orot Israel College and Michlalah Jerusalem College. ORCID: 0009-0003-8946-6869. Email: xx7758@gmail.com
