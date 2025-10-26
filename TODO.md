# TODO: Make Learning Dashboard Dynamic

## Steps to Complete:

- [x] Update registration.html: Add default courses array to newUser object during registration.
- [x] Update loginform.html: Add courses array to pre-defined users.
- [x] Update dashboard.html: Modify the script to dynamically calculate and display stats from currentUser.courses.
  - Ongoing Course: Count courses with unwatched videos (watchedVideos < totalVideos).
  - Pending Lessons: Sum of (totalVideos - watchedVideos) across all courses.
  - Assignments Completed: Sum of watchedVideos across all courses.
  - Overall Performance: (total watched / total videos) \* 100 as percentage.
- [x] Test the dashboard by launching in browser and verifying calculations.

## Notes:

- Default courses for new users: HTML Basics (20 total, 15 watched), CSS Advanced (10 total, 10 watched).
- For existing users without courses, add empty array (but since we're updating pre-defined, it should be fine).
- Replace hardcoded values in stats section with dynamic ones.
