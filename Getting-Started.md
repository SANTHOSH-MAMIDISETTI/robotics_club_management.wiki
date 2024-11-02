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

For more details, see the **[CONTRIBUTING.md](https://github.com/SANTHOSH-MAMIDISETTI/robotics_club_management/blob/master/CONTRIBUTING.md)** file.

---
