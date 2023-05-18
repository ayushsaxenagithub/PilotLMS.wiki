## Project Details

This project is a web application designed to manage user profiles, organizations, teachers, students, courses, and related entities. The application allows users to create and update their profiles, join courses, and interact with course content.

### Models Overview

#### Profile Model
The `Profile` model represents user profiles and includes fields such as name, user reference, email, phone number, status (Student, Teacher, Organization), profile image, short bio, detailed information, and links to social media profiles.

#### Organization Model
The `Organization` model represents organizations and includes a foreign key reference to the associated profile, description, location, website URL, founding year, and employee count.

#### Teacher Model
The `Teacher` model represents teachers and includes a foreign key reference to the associated profile, organization, department, qualification, bio, date of birth, and research interests.

#### Student Model
The `Student` model represents students and includes a foreign key reference to the associated profile, department, and date of birth.

#### Tags Model
The `Tags` model represents tags used for categorizing courses and includes a name field.

#### Course Model
The `Course` model represents courses and includes fields such as name, organization reference, teacher reference, enrolled users, tags, description, course image, price, small description, details of what has been learned, creation and update timestamps, rating, total number of videos, video duration, and total number of modules.

#### Enrollment Model
The `Enrollment` model represents the enrollment of a student in a course and includes foreign key references to the course and student.

#### Module Model
The `Module` model represents modules within a course and includes fields such as name, course reference, module number, description, total number of videos, total number of notes, and duration.

#### Video Model
The `Video` model represents videos within a module and includes fields such as name, video number, course reference, module reference, video file, and duration. The duration is automatically calculated by analyzing the video file.

#### Comment Model
The `Comment` model represents comments made by users on videos or courses. It includes fields such as user reference, description, and foreign key references to the associated video or course.

#### SubComment Model
The `SubComment` model represents sub-comments made by users on existing comments. It includes fields such as user reference, comment reference, and description.

#### Notes Model
The `Notes` model represents notes created by users on videos, modules, or courses. It includes fields such as user reference, description, note number, and foreign key references to the associated video, module, or course.

#### UserProgress Model
The `UserProgress` model represents the progress of a user in a course. It includes fields such as user reference, course reference, number of videos watched, total number of videos, last watched video reference, and progress percentage.

#### CourseProgress Model
The `CourseProgress` model represents the progress of a course overall. It includes fields such as course reference, total number of videos, number of videos watched, total number of enrolled users, and total progress percentage. The progress percentage is calculated based on the number of videos watched and the total number of videos multiplied by the total number of enrolled users.

#### Quiz Model
The `Quiz` model represents quizzes associated with videos. It includes fields such as video reference, start time, and pass mark.

#### Question Model
The `Question` model represents questions within a quiz. It includes fields such as quiz reference and question text.

#### Answer Model
The `Answer` model represents answers to questions. It includes fields such as question reference, answer text, and a flag indicating whether the answer is correct.

#### Attempt Model
The `Attempt` model represents user attempts at quizzes. It includes fields such as user reference, quiz reference, start time, and end time.

### Functionality Overview

The web application provides the following functionality:

- User registration and login system.
- Creation and management of user profiles with personal information and social media links.
- Creation and management of organizations with descriptions, locations, websites, and founding years.
- Creation and management of teachers with associated profiles, organizations, qualifications, and research interests.
- Creation and management of students with associated profiles and departments.
- Categorization of courses using tags.
- Creation and management of courses with associated organizations, teachers, tags, descriptions, and course content.
- Enrollment of students in courses.
- Creation and management of modules within courses with associated videos and notes.
- Uploading and management of videos with associated modules and courses.
- Commenting and sub-commenting on videos and courses.
- Creation and management of notes on videos, modules, and courses.
- Tracking user progress in courses and overall course progress.
- Creation and management of quizzes associated with videos.
- Creation and management of quiz questions and answers.
- Monitoring user quiz attempts.

This project aims to provide a comprehensive platform for managing user profiles, organizations, courses, and related entities, while also enabling collaboration, learning, and progress tracking.
