# Campus Hub (Smart University Services)

A mobile app that gathers daily university services in one place: announcements, class timetable, course materials, grades and campus events.  
Built for students, instructors and admins.

CS303 Mobile - course project.

## Required features

- Registration and role-based login
- Announcements feed filtered by faculty or course
- Weekly timetable that works offline (Room cache)
- Course pages with materials
- Grades inquiry and instructor grade entry
- Events with RSVP
- Search and filter
- Admin dashboard

## Team and module division

| Module | Team member | Responsibilities |
| --- | --- | --- |
| Authentication & Profiles | TBD (Team Leader) | Splash, login, register, profile and edit profile screens. JWT authentication and role middleware. DB: users, roles, hashed passwords. Also responsible for the repo, branch merging, final integration and this README. |
| Announcements & Notifications | sydmnsyshhd-png | Announcements feed, announcement detail screen, create/edit for instructor and admin, filter by course, in-app or push notification. DB: announcements and read status. |
| Timetable & Events | TBD | Weekly timetable, events list, event details and RSVP. DB: timetable_slots, events, event_rsvps. Also responsible for the Room cache so the timetable works offline. |
| Courses & Materials | mariameraky59-debug | My courses, course page, materials list, upload for instructor, open/download file, search and filter. DB: courses, enrollments, materials. |
| Grades & Admin | MariamMo012 | Student grades screen, instructor grade entry, admin screens for users and courses, test cases and test report, API documentation and user manual. DB: grades and admin statistics queries. |

## Suggested database entities

users, roles, courses, enrollments, announcements, materials, timetable_slots, grades, events, event_rsvps

## Note

Each member implements the screens, API endpoints and database tables of their own module.
