# Software Engineering Project - Team 5 (Jan 2025)

### Figma Wireframe
[Click here to view the wireframe](https://www.figma.com/design/hjqwjhetRNR3TGrZcva1A7/Wireframe?node-id=0-1&p=f&t=KNeYRGAjbCUJwFbl-0)

### Drive Link for Milestone Submission
[Click here for the milestone submission](https://drive.google.com/drive/u/1/folders/1-ekm3obaY1Oia_4WsIIS2XewM2Rb2-fU)

### Project Document
[Click here to view the project document](https://docs.google.com/document/d/1bxUZ0kNK_U0s03TKxGp1TqTL29k3HQkiuHbMH1cqLZk/edit?tab=t.0#heading=h.uqcmipq6429b)

---

## Steps to Run the Project:

### To run our application on your local device, you will need to have the following installed:
    Python 3.10
    Pip
    Node.js

1. For Backend:
    create your environment in root directory (use python 3.10)
   ```bash
   python -m venv env
    ```

    activate your environment
        1.for bash terminal
   
        ```bash
        source env/bin/activate
        ```
        2.for windows/powershell
   
        ```bash
        .\env\Scripts\Activate
        ```
    install all dependencies

    ```bash 
    pip install -r requirements.txt
    ```

    2 API calls in postman for loading knowledge base of chatbot
        creating Knowledge base :method post , localhost:5000/api/chatbot/create_knowledge_base
        Loading Knowledge Base : method post , localhost:5000/api/chatbot/load_knowledge_base

   Run this to start backend server
   ```bash
   python my_app/flask_backend/app.py
   ```



3. Navigate to frontend directory:
    ```bash
    cd my_app/react_frontend

    Run these commands in terminal
    ```bash
    npm install 
    npm start 
    ```


### Login Credentials

### Student Dashboard:

    Username: student@ds.study.iitm.ac.in
    Password: student


### Instructor Dashboard:

    Username: instructor@study.iitm.ac.in
    Password: instructor



###  NAVIGATE THROUGH NAV BAR TO ACCESS DIFFERENT PAGES.


### List of Backend API: (Basic Need)

    # For student side

    login
    my_courses (already existing but needs to be modified)
    Assignment
    Profile
    Study Buddy
    Logout
    submitting assignments

**before adding any API just check wether it pre exist or not in app.py**

    # For Instructor Side

    Course_management (For managing graded assignments and all (etc))
    Course_content (for editing course content)
    Study Buddy
