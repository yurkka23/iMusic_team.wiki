# Smoke Testing
Smoke testing ensures that the core functionalities of the application work after a new build, confirming the system's basic stability before proceeding with full testing.

Smoke testing was manually executed for the IMusic. Was walked through key user scenarios such as authentication, audio playback, playlist management, profile actions, and file uploads. The outcomes were recorded with [notes](https://www.notion.so/1d67f0f41a098007a508d7aee54ccd44?v=1d67f0f41a0981bb85db000cf72ea7aa&pvs=4), priorities, and statuses for each test case.
***

| ID     | Test Type        | Test Name                                    | Result | Notes                                                 | Priority | Status      |
|--------|------------------|----------------------------------------------|--------|-------------------------------------------------------|----------|-------------|
| SMK-01 | Authentication    | Register new user                            | ✅     | User successfully registered with valid credentials   | –        | –           |
| SMK-02 | Authentication    | Login with valid credentials                 | ✅     | Redirects to dashboard after login                    | –        | –           |
| SMK-03 | Authentication    | Sign in with empty form                      | ❌     | No warning about required fields                      | Medium   | In Progress |
| SMK-04 | Authentication    | CAPTCHA & input validation during registration | ❌     | CAPTCHA and email/phone format checks are missing     | High     | In Progress |
| SMK-05 | Authentication    | Logout                                       | ✅     | Redirects to login page                               | –        | –           |
| SMK-06 | Playlist          | Create new playlist                          | ✅     | Playlist saved and listed                             | –        | –           |
| SMK-07 | Playlist          | Add track to playlist                        | ❌     | Button does not trigger any action                    | High     | In Progress |
| SMK-08 | Audio Playback    | Play a song                                  | ✅     | Audio streaming works normally                        | –        | –           |
| SMK-09 | Audio Playback    | Pause/resume playback                        | ✅     | Playback resumes from where it was paused             | –        | –           |
| SMK-10 | Audio Playback    | Like a song                                  | ✅     | Liked song appears in favorites                       | –        | –           |
| SMK-11 | Audio Playback    | Remove song from favorites                   | ✅     | Removed successfully                                  | –        | –           |
| SMK-12 | Audio Playback    | Filter songs by genre                        | ✅     | Filters applied and reflected instantly               | –        | –           |
| SMK-13 | User Profile      | View profile                                 | ✅     | User info displays correctly                          | –        | –           |
| SMK-14 | User Profile      | Edit profile                                 | ✅     | Profile changes are saved                             | –        | –           |
| SMK-15 | User Profile      | Upload profile image                         | ✅     | Image previewed and saved                             | –        | –           |
| SMK-16 | User Profile      | Promote user to singer role                  | ❌     | Change not persisted                                  | Medium   | Open        |
| SMK-17 | Song Upload       | Upload song (artist role)                    | ❌     | Upload accepts invalid formats (e.g., .txt)           | High     | Open        |
| SMK-18 | Song Upload       | Upload validation: file type and size        | ❌     | No restrictions on file type or size                  | High     | Open        |
| SMK-19 | Navigation        | Navigate via menu (Home → Playlist → Upload) | ✅     | All pages accessible and load fast                    | –        | –           |
| SMK-20 | UI Responsiveness | Open mobile view                             | ✅     | Responsive layout functions correctly                 | –        | –           |
| SMK-21 | Notifications     | View user notifications                      | ✅     | Notifications displayed and marked as read            | –        | –           |

***
