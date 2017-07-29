If you created projects before you the introduction of the IAM Organization, you may have projects that are owned by your G Suite users but which are not part of your Organization.

The **import_projects.py** script will handle the following:
1. Retrieve a list of users in your G Suite domain
2. For each user, retrieve a list of GCP projects that the user can see
3. Identify projects that are 1) owned a domain user and 2) are not part of an organization
4. Display a list of all of these domain projects without an organization
5. Ask for confirmation to proceed.
6. Add a service account as an owner of each project.
7. Add each project to the organization.
