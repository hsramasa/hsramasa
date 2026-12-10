# Hi there 👋

My name is Harish Ramasamy and I am a senior at North Carolina State University majoring in Computer Science with an AI concentration and minoring in Mathematics. While I can't show the entire code for some of my projects, I have attached a little bit more information about some of the interesting stuff I've done over the last few years.

# Technologies

- Languages: Python, Java, JavaScript, C, R, HTML, CSS, SQL
- Frameworks/Libraries: Node.js, Express, Pandas, NumPy, Bootstrap, React, REST APIs, Hibernate, Handlebars
- Developer Tools: GitHub, Docker, Postman, VS Code, IntelliJ, Eclipse, Jupyter Notebook, Figma
- Security/Testing: SonarQube, Snyk, OWASP Zap, OWASP Threat Dragon
- Database/Storage: PostgreSQL, MySQL, MinIO

# Projects

## Interactive Shake Table Test Database

### Team
- David Giang
- Harish Ramasamy
- Kristika Sedai
- Quinn Merkel
- Ethan Xu

### Description
- Built a shake table test management web application that allows admins to upload and manage tests and visitors to view synchronized videos and graphs using a Vite + React frontend, FastAPI backend, PostgreSQL, and MinIO storage
- Implemented playback functionality that synchronizes up to 3 videos and 3 Plotly.js graphs and corrects playback when videos drift more than 0.04 seconds out of sync
- Designed an adjustable workspace that allows users to drag and resize videos and up to 3 graphs selected from 8 available options created with uploaded Excel data, including displacement, acceleration, hysteretic force, and rebar strain profiles
- Added sign-up functionality for users not affiliated with North Carolina State University with client and server-side error handling and authenticated one-click download of run data as a ZIP file
- Gathered requirements, built wireframes using Figma, incrementally developed the application, and validated functionality with a pytest suite (91% backend coverage, 100% passing) and a system test plan (100% passing)
- Handed off the application to the Constructed Facilities Lab at NC State University to deploy and manage their shake table tests

## GhostHunter - AI-Powered Automated Microservice Monitoring and Recovery

### Team
- Liam Hu
- Declan Leffler
- Harish Ramasamy
- Manav Shah

### Description
- Developed GhostHunter, an AI-powered microservice manager that monitors Docker events and health checks to detect when application services fail.
- Investigated service failures using service state, logs, and metrics, then sent the collected information to Gemma 4 to generate potential fixes.
- Implemented safeguards to validate AI-generated actions against an allowlist, execute permitted fixes, verify service recovery, retry unsuccessful fixes, and generate postmortem reports.
- Created for the 2026 HacktoberFest Hackathon with Manav Shah, Declan Leffler, and Liam Hu

## Housing Management Progressive Web Application

### Team
- Sparsh Koyambreth
- Harish Ramasamy

### Description
- Developed a full-stack housing management app using Node.js, Express, and MariaDB that allows students to manage housing, payments, and profiles, and admin to manage user applications, packages, and other accounts
- Implemented key frontend pages and functionality, such as payment and housing application pages, using Express, Handlebars, and Bootstrap to create dynamic and responsive layouts
- Enabled offline and PWA functionality by adding service workers with a cache-first strategy and installability as a native application
