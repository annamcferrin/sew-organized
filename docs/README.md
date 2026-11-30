# Sew-organized
> Keep your sewing projects all together.

A web app for organizing sewing projects and alterations.

**author:** Anna McFerrin | **project:** dev|echo | **version:** 1.0 | **date:** 2026-11-30

### User Story

- **As a** person who sews and alters clothing
- **I want** to keep track of my current projects and save ideas for projects I would like to start
- **So that** I can stay organized and keep track of what I want to work on

### Narrative

Keeping track of sewing projects and alterations can become difficult when ideas, supplies, progress, and dates are not organized in one place. Sew Organized is designed for people who sew and alter clothing to keep track of current projects and projects they would like to start. The Delta version builds on the original Bravo interface by adding functional sign-in and sign-out, user and admin roles, project creation, viewing, editing, and deletion. Project data is loaded from JSON and changes are saved using sessionStorage. An admin dashboard allows administrators to view project information, session details, and the current application state. Future versions could include a database and individual user accounts for storing projects long-term.

The Echo version focuses on deploying the existing application to GCP using the cloud infrastructure configured during ECHO LAB.

### Simple Test

- [x] 🧪 **TEST:** Can a user sign in and access features based on their role?
- [x] ✅ **PASS:** A regular user can sign in and use the app without seeing admin-only controls. An admin can sign in and access the Admin Dashboard and Delete controls.
- [ ] ❌ **FAIL:** A user cannot sign in, or a regular user can access admin-only controls.

### Current Functionality

- **Authentication (AuthN):** Users can sign in and sign out using test accounts stored in users.json.
- **Authorization (AuthZ):** Admin and regular user roles have different permissions. Only admins can access the Admin Dashboard and delete projects through the application interface.
- **JSON Data:** Starting project data is loaded from projects.json using fetch() and displayed on the homepage.
- **CRUD Operations:** Users can create, read, and update sewing projects. Admins can also delete projects.
- **sessionStorage:** Project information and user sessions are saved during the browser session and survive page refreshes.
- **APP State:** The appState object stores application information, the current user, project data, and session information.
- **Admin Dashboard:** Admins can view current projects, sessionStorage keys, formatted application state JSON, and browser information.

### Technology Stack

HTML5 | CSS3 | JavaScript | JSON | Fetch API | DOM | sessionStorage | jQuery | Bootstrap 5 | Bootstrap Icons | Normalize.css | Google Fonts | Git | GitHub | GitHub Pages | Google Cloud Platform | Debian Linux | Nginx | SSH | HTTPS

## ECHO Deployment

### Application Links

- **GitHub Repo:** [Sew Organized Repository](https://github.com/annamcferrin/sew-organized)
- **GitHub Pages:** [GitHub Pages](https://annamcferrin.github.io/sew-organized/)
- **GCP Deployment:** [Sew Organized](https://anna.barrycumbie.com/sew-organized/)
- **GCP External IP:** 34.134.193.64
- **SSH Verification:** [SSH Verification Issue #2](https://github.com/annamcferrin/sew-organized/issues/2)

### Deployment Summary

This application is deployed to a Google Cloud Compute Engine VM running Debian Linux and Nginx.

I reused my existing VM, static external IP address, subdomain, Nginx installation, and HTTPS configuration from ECHO LAB. I cloned my Sew Organized repository onto my VM and copied the application files into the Nginx document root. I tested the deployed application and verified that the CSS, JavaScript, navigation, and interactive features work correctly.

### Linux Commands

- `git clone` clones the GitHub repository onto the VM.
- `sudo cp -r` copies application files and directories to the Nginx document root.
- `curl -I` tests the web server's HTTP response headers.
- `git pull` retrieves updated files from GitHub.
- `ls -la` displays files and directories.
- `cd` changes the current directory.

## SSH Access Verification

I successfully connected to my GCP VM from my local computer using SSH key authentication. I verified my connection using the `whoami`, `hostname`, and `pwd` commands.

My personal public SSH key was added through GCP VM metadata without removing the instructor's existing public key.

- [SSH Verification Issue #2](https://github.com/annamcferrin/sew-organized/issues/2)

### Project Structure

```text
sew-organized/
├── index.html
├── css/
│   └── styles.css
├── data/
│   ├── projects.json
│   └── users.json
├── js/
│   ├── add-project.js
│   ├── admin.js
│   ├── app.js
│   └── signin.js
├── pages/
│   ├── add-project.html
│   ├── admin.html
│   └── signin.html
└── docs/
    └── README.md
```

### Data Flow

```text
AUTH ──────────────────┐
                       │
STATIC JSON ──fetch()──┼──→ APP STATE
                       │       ↓
USER INPUT ────────────┘   sessionStorage
                               ↓
                              DOM
```

### Testing

- **Authentication:** Tested signing in and signing out with both user and admin accounts.
- **Authorization:** Verified that regular users cannot access admin-only features through the application interface and that admins can access the Admin Dashboard.
- **CRUD:** Tested adding, viewing, editing, and deleting sewing projects.
- **sessionStorage:** Verified that project changes remain after refreshing the page.
- **Admin Dashboard:** Verified that project data, user information, sessionStorage keys, and appState JSON are displayed.
- **GitHub Pages:** Tested the deployed application with both user and admin accounts during Delta.
- **GCP Deployment:** Verified that the application loads through HTTPS and that the CSS, JavaScript, navigation, and interactive features work.
- **SSH Access:** Verified successful SSH access from my local computer to my GCP VM.

### Validation + Accessibility

During Bravo, I checked all three HTML pages using the W3C HTML Validator. All three passed with no errors or warnings.

I used Chrome DevTools to check the console and fixed an issue with the search input missing an `id` or `name` attribute.

I also used Lighthouse to review accessibility, performance, best practices, and SEO. My accessibility score improved from 95 to 100 after I adjusted some CSS colors to improve contrast while keeping my original color scheme.

My final Lighthouse scores from Bravo were:

- Performance: 97
- Accessibility: 100
- Best Practices: 100
- SEO: 90

### Known Issues

- Project data is stored in sessionStorage rather than a database, so changes are not permanently saved after the browser session ends.
- Authentication and authorization are implemented on the front end for instructional purposes.

### Attribution

- **Bootstrap documentation:** Used Bootstrap documentation and examples for the navbar, forms, buttons, and cards.
- **Course examples:** Used examples provided in class and Codecademy as references for HTML structure, JavaScript, JSON data, authentication, authorization, organizing project files, and deploying the application to GCP.
- **AI assistance:** Used ChatGPT to help understand assignment requirements, explain JavaScript concepts, troubleshoot code, implement authentication and authorization, work with JSON and sessionStorage, test CRUD functionality, and follow the GCP deployment instructions. I reviewed and tested the code throughout development.
