Design and implement RESTful APIs that utilize HTTP Methods to handle basic CRUD operations 
through this simple school registration system.

Each person has Firstname, Lastname, Birthday, Age and it can be student or a teacher.
Each student has StudentIDNumber, Adviser, OldGPA , IsStarSection.
Each teacher has HandledStudents, TeacherIDNumber, IsStarSectionAdviser
Students max population is 25 while teachers is 5.


1.	Able to add new student and new teacher
2.	Able to retrieve all students/teachers
3.	Able to retrieve specific student or teachers based on StudentIDNumber or TeacherIDNumber, respectively.
4.	Able to retrieve specific student or teachers based on FirstName or substring of the firstname.
5.	Able to distinguish if the student is star section or not. 
* Star section requires > 95 OldGPA. 
* Only qualified students can be put in StarSectionAdviser.
5:1 ratio of students into teacher. If teacher is already full, randomly assign to a new teacher. 
6.	Able to update details
7.	Able to Delete students only
8.	Add proper validations. 
