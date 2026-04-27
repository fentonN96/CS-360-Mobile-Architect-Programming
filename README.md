# CS-360-Mobile-Architect-Programming

# Briefly summarize the requirements and goals of the app you have developed. What user needs was this app designed to address?
The Weight Tracking App had been designed to help users stay inspired on their health journey; by giving them a simple and supportive way to track daily weight, log exercises, and visualize progress. The goal was to create an app that reduces stress, provides emotional support through clear visuals and optional motivational SMS alerts. This also had user's needs such as easy data entry, visual progress tracking, goal setting, and a friendly UI that feels encouraging rather than overwhelming.

# What screens and features were necessary to support user needs and produce a user-centered UI? How did your UI designs keep users in mind? Why were your designs successful?
This application has a greeting screen, login/create account screen, main dashboard with a progress chart, daily weight entry screen, goal weight setup, an exercise entry, and an SMS permission screen. Each screen was designed with simplicity, readability, and emotional encouragement in mind. Large tap targets, clean spacing, and clear navigation helped users feel comfortable and supported. The UI was functioning properly because it stayed focused on reducing cognitive load and making the experience feel positive and easy to follow.

#  How did you approach the process of coding your app? What techniques or strategies did you use? How could those techniques be applied in the future?
I approached coding by breaking the app into smaller functional pieces—login logic, database tables, CRUD operations, navigation, and SMS permissions. I connected each UI screen to its backend functionality step by step; testing sets of code was implemented to reduce the risks of errors later. In addition, I used structured debugging, clear method organization, and consistent naming to stay organized. These strategies can be applied to any future project to keep development manageable and prevent issues from piling up.

# How did you test to ensure your code was functional? Why is this process important, and what did it reveal?
I tested the app by running it on the emulator, checking each screen individually, verifying database updates, and testing SMS permission flows (granted vs. denied). I also tested navigation paths and error handling. This process is important because it reveals issues early—such as missing finish() calls, incorrect database paths, or UI elements not updating. Testing showed me how small logic errors can affect the user experience and how important it is to validate every feature.

# Consider the full app design and development process from initial planning to finalization. Where did you have to innovate to overcome a challenge?
One of the challenges was handling SMS permissions correctly, especially making sure the app behaved consistently whether the user granted or denied permission. I had to change some of the logic so the screen closed properly in both cases. Another challenge was connecting the UI to the database in a clean, organized way. I had to rethink how data flowed between screens to keep everything functional and user-friendly.


# In what specific component of your mobile app were you particularly successful in demonstrating your knowledge, skills, and experience?
I was successful in making the dashboard and data‑tracking functionality. Connecting the UI to the SQLite database, updating entries, and displaying progress in a clear visual format showed my ability to combine UI design with backend logic. I also demonstrated strong problem‑solving skills in handling SMS permissions and ensuring the app remained functional even when permissions were denied.
