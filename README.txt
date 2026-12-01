BIT 2214 / HBT 2305: Object-Oriented Analysis and Design
Assignment 85555 - editable models

Dedicated modeling application: PlantUML 1.2026.10.
Figures 1-6 use UML. Figure 7 is a supplementary PlantUML SALT UI prototype.

FILES AND QUESTIONS
01_doctors_office.puml           Q2(c): use case diagram
02_university_domain.puml        Q3(b): conceptual class diagram
03_entertainment_activity.puml   Q3(c): activity diagram with swimlanes
04_car_hire_architecture.puml    Q4(b): deployment architecture
05_car_hire_components.puml      Q4(b): components and interface contracts
06_car_hire_ui_states.puml       Q4(b): UI screen-state behavior
07_car_hire_ui_wireframe.puml    Q4(b): supplementary interface layout

Each source is in uml/. Matching SVG and high-resolution PNG exports are in diagrams/.
Edit the .puml files in PlantUML or any editor with PlantUML integration.
Do not treat the exported PNG files as the editable model sources.

RENDERING
Get the official PlantUML 1.2026.10 JAR from https://plantuml.com/download
Use Java 17 or later. Run these commands at the repository root, replacing
/path/to/plantuml.jar with the downloaded JAR path:

PLANTUML_LIMIT_SIZE=16384 java -Djava.awt.headless=true -jar /path/to/plantuml.jar -charset UTF-8 -tpng -o ../diagrams uml/*.puml
PLANTUML_LIMIT_SIZE=16384 java -Djava.awt.headless=true -jar /path/to/plantuml.jar -charset UTF-8 -tsvg -o ../diagrams uml/*.puml

The UML sources select Smetana layout, so no separate Graphviz installation is required.
The large size limit prevents the activity export from being cropped.

MODELING ASSUMPTIONS
- The university scenario's word "lecturers" means lecture courses.
- ResearchDepartment denotes the university department.
- Staff have a single departmental affiliation in the modeled example.
- Student, professor and assistant roles may overlap.
- LectureCourse and LabCourse are disjoint and collectively cover Course.
- The entertainment scenario is interpreted as hire/loan: issue and use/return
  bridge the gap between payment and the stated return to stock.
- Car-hire scope, tariffs, deposit and technical architecture are proposed design
  assumptions because the question provides no detailed business rules.

COURSE MATERIALS
The separate report cites the supplied JKUAT SODeL lessons on methodology,
UML/use cases, requirements, class modeling, interactions, dynamic diagrams,
and the Unified Process. The original learning materials are not redistributed here.
The completed report PDF is supplied separately for review and Moodle submission.
