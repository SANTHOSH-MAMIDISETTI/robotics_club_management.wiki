### **1. Home**

**Title**: Robotics Club CMS Overview

**Content**:

Welcome to the **Robotics Club CMS Project**! This CMS (Content Management System) is designed to enhance our robotics club's operations by providing a platform that facilitates communication, task management, and role-specific access for mentors, mentees, and administrators. Our primary goal is to streamline club activities, improve tracking and feedback, and provide a space for collaboration and learning.

Explore the pages in this Wiki to understand the CMS’s features, setup instructions, and contribution guidelines. New and experienced contributors alike are encouraged to join us in developing this project.


### **2. Getting Started**

**Title**: Setting Up the Development Environment

**Content**:

**Requirements**:
- **Backend**: Python, Django
- **Database**: MongoDB for document storage
- **Frontend**: React (potentially, for advanced frontend features)

**Setup Guide**:
1. **Clone the Repository**: Start by cloning the repository to your local machine:
   ```bash
   git clone https://github.com/SANTHOSH-MAMIDISETTI/robotics_club_cms.git
   cd robotics_club_cms
   ```
2. **Install Dependencies**:
   - Set up a virtual environment:
     ```bash
     python -m venv venv
     source venv/bin/activate  # On Windows: venv\Scripts\activate
     ```
   - Install required packages:
     ```bash
     pip install -r requirements.txt
     ```
3. **Configure MongoDB**:
   - Install MongoDB and ensure it’s running locally.
   - Update your Django settings to connect to MongoDB.

4. **Run the Development Server**:
   ```bash
   python manage.py runserver
   ```
   Visit `http://127.0.0.1:8000` to view the CMS locally.

**Branching and Workflow**:
- **Branching**: Follow our branching conventions for structured contributions. For example, use feature branches (`feature/your-feature-name`) for new features and fix branches (`fix/issue-name`) for bug fixes.
- **Pull Requests**: Submit PRs with a clear description, and request a review once ready.

For more details, see the **CONTRIBUTING.md** file.



### **3. Project Status**

**Title**: Feature Status and Progress Tracking

**Content**:

Stay up-to-date with the progress of key features in the Robotics Club CMS. This table will be regularly updated as we progress.

| **Feature**                   | **Status**    | **Description**                                                    |
|-------------------------------|---------------|--------------------------------------------------------------------|
| Public Dashboard              | In Progress   | Displays achievements and login prompt.                            |
| Mentor Portal                 | In Progress   | Allows mentors to track mentees’ tasks and attendance.             |
| Mentee Portal                 | In Progress   | Task submission and progress tracking features.                    |
| Admin Portal                  | Planned       | Full access to manage club members and make announcements.         |
| Resource Library              | In Progress   | Document repository for all logged-in users.                       |
| Staff / Faculty dashboard     | Planned       | Feature for topic-specific discussions organized by faculty        |

> **Note**: Keep an eye on the Issues section for more details on specific tasks within these features.

---

### **4. Role-Based Portals**

**Title**: Role-Based Features and Permissions

**Content**:

The Robotics Club CMS offers role-specific portals tailored to the needs of each user. Here’s a breakdown of functionality based on roles:

- **Mentor**:
  - **Mentee Overview**: View mentee progress, attendance, and task completion status.
  - **Comments & Feedback**: Provide feedback and guidance on mentee progress.
  - **Action Proposal**: Suggest actions (escalations or recognitions) for mentees, pending approval from admins.

- **Mentee**:
  - **Attendance Report**: View personal attendance and participation metrics.
  - **Task Submission**: Submit tasks, track progress, and view mentor feedback.

- **Admin/Core Committee**:
  - **Full Access**: Manage users, roles, and club-wide announcements.
  - **Project and Resource Management**: Assign projects and allocate resources to groups.

- **General Features** (available to all logged-in users):
  - **Resource Library**: Access project-relevant documents.
  - **Forum & Discussion Spaces**: Participate in discussions related to club projects and events.
  - **Achievements & Participation Highlights**: Track club achievements and view featured projects.

---

### **5. Public Dashboard**

**Title**: Public Dashboard Overview

**Content**:

The Public Dashboard provides an overview of the Robotics Club for all visitors, including potential members and contributors.

**Features**:
1. **Join Us / Login**:
   - **Join Us**: A prompt that shows club management structure and achievements, with a call to join the club.
   - **Login**: Redirects to a secure login page where members can use Discord credentials to log in.

2. **Achievements Section**:
   - A showcase of club accomplishments, like awards and events (e.g., GUJCOST, ROBOCON), with links for more information.

> **Purpose**: The public dashboard serves as a recruitment tool and highlights the club’s accomplishments.

---

### **6. How to Contribute**

**Title**: Contribution Guidelines

**Content**:

We welcome all contributors! Here’s how you can get involved:

- **Finding Tasks**: Check the **Issues** tab for open tasks. Tasks are labeled based on priority and complexity, so you can find ones suited to your experience level.
- **Suggesting Improvements**: Have ideas? Open a new issue or join a discussion to share your thoughts.
- **Submitting Pull Requests**:
  - Make sure your changes follow the branch naming conventions.
  - Add a clear description of your PR and request a review when it’s ready.

For detailed guidelines, see the **CONTRIBUTING.md** file.

**Focus Areas for Contributions**:
   - **UI/UX Enhancements**: Improve React frontend responsiveness and accessibility.
   - **Backend Optimization**: Help optimize MongoDB integration and performance.
   - **Documentation**: Improve guides and documentation for users and contributors.

---

### **7. Future Plans**

**Title**: Roadmap and Upcoming Features

**Content**:

Our roadmap highlights planned features and goals for future development:

1. **Enhanced Role Permissions**: Add more refined access control for different user roles.
2. **Automated Testing**: Introduce testing for a more reliable codebase.
3. **Mobile Responsiveness**: Make the CMS user-friendly on mobile devices.
4. **Advanced Analytics**: Provide insights into attendance and participation for mentors and admins.

This roadmap provides a high-level direction for our contributors, showing where help might be needed next.

---

### **8. Frequently Asked Questions (FAQ)**

**Title**: Common Questions for New Contributors

**Content**:

**Q: How do I set up MongoDB with Django?**
   - Follow the instructions in the **Getting Started** page for configuring MongoDB in Django.

**Q: How do I find information on roles and permissions?**
   - Check the **Role-Based Portals** page for details on specific permissions and role-based features.

**Q: How do I suggest a new feature?**
   - Open a new issue, describing your idea and its benefits to the project.

> **Purpose**: This page addresses common questions to make onboarding smoother for new contributors.
