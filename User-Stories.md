## - Users

### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

### Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the `/login` page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the `/signup` or `/login` pages:
    - I can click on a Demo User button to log in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

- As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to a splash page for the website.
      - So that I can easily log out to keep my information secure.

## - Projects

### Create Projects

- As a logged-in user, I want to be able to create new projects.
  - When I'm on the `/home` page:
    - I can create a new project.
      - So that I can organize a plan for whatever project I am starting.

### Viewing Projects

- As a logged in user, I want to be able to view all of the projects I own or am a part of.

  - When I'm on the `/home page:
    - I can view all the view all of the projects I own or am a part of. Both on the home page and on the left navigation bar.
      - So that I can see hop into whatever project I need and start working on tasks.


- As a logged in user, I want to be able to view a specific project and its associated tasks.
  - When I'm on the `/projects/:projectId` page:
    - I can view the tasks assigned for the project like the their due date and who is assigned to them.
      - So that I can see projects that my coworkers or other users are working on.

### Updating Projects

- As a logged-in user, I want to be able to edit my projects by clicking an Edit button associated with the project anywhere on it's single project page.
  - When I'm on the `/projects/:projectId` page:
    - I can click "Edit" to make permanent changes to the project I have created.
      - So that I can fix any errors I made in my project or update it's details.

### Deleting Projects

- As a logged-in user, I want to be able to delete my projects by clicking a Delete button associated with the project on the single project page where the project appears in.
  - When I'm on the `/project/:projectId` page:
    - I can click "Delete" to permanently delete a project I have created.
      - So that when I realize I shouldn't have created a project, I can easily remove it.

## - Tasks

### Create Tasks

- As a logged-in user, I want to be able to create new tasks.
  - When I'm on the `/project/:projectId` page:
    - I can create a new task.
      - So that I can organize a task for me and my teammates to work on.


### Viewing Tasks

- As a logged in user, I want to be able to view all of the tasks I or others are assigned.

  - When I'm on the `/projects/:projectId` page:
    - I can view all tasks assigned for a project with basic details about it.
      - So that I can see tasks that I or my coworkers are working on.

- As a logged in user, I want to be able to view a specific task and its associated details.

  - When I'm on the `/projects/:projectId` page:
    - I can view the details of a single task assigned for a project like the their due date and who is assigned to it.
      - So that I can see detailed information about tasks that I or my coworkers are working on.

### Updating Tasks

- As a logged-in user, I want to be able to edit my Tasks by clicking an Edit button associated with the task where it appears on the project page.
  - When I'm on the `/projects/:projectId` page:
    - I can click "Edit" to make permanent changes to the Task I or my teammates have created.
      - So that I can fix any errors I made in my Task or update it's details.

### Deleting Tasks

- As a logged-in user, I want to be able to delete my or my teammates Tasks by clicking a Delete button associated with the Task on the single project page where the Task appears in.
  - When I'm on the `/project/:projectId` page:
    - I can click "Delete" to permanently delete a Task I have created.
      - So that when I realize I shouldn't have created a Tasks, I can easily remove it.
