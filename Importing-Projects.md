If you created projects before the introduction of the IAM Organization, you may have projects that are owned by your G Suite users but which are not part of your Organization.

The **import_projects.py** script will handle the following:
1. Retrieve a list of users in your G Suite domain
2. For each user, retrieve a list of GCP projects that the user can see
3. Identify projects that are 1) owned a domain user and 2) are not part of an organization
4. Display a list of all of these domain projects without an organization
5. Ask for confirmation to proceed.
6. Add a service account as an owner of each project.
7. Add each project to the organization.

## Example Run
```
> ./run.sh import_projects.py google@alienwebshop.com
Retrieving users from Google Admin SDK Directory API...
Found 13 users in domain.

Scanning all users for projects without a parent...
  karlsson@alienwebshop.com:
    * alienewbshop-test-project01: alienewbshop-test-project01 [367392543796] (ACTIVE)
    * alienewbshop-test-project02: alienewbshop-test-project02 [746509671927] (ACTIVE)
    * alienewbshop-test-project03: alienewbshop-test-project03 [216920026645] (ACTIVE)

Found 3 projects to import:
   * alienewbshop-test-project01 (karlsson@alienwebshop.com)
   * alienewbshop-test-project03 (karlsson@alienwebshop.com)
   * alienewbshop-test-project02 (karlsson@alienwebshop.com)

Preparing to move 3 projects into org: alienwebshop.com...
   ---> Are you sure you want to continue? [y/N]: y

Organization: alienwebshop.com [685489917344] (customer: C0396o3ey)

   * alienewbshop-test-project01:
      + added project to organization 685489917344.
      + added gcp-tools@ltk-gcp-tools.iam.gserviceaccount.com as project owner.

   * alienewbshop-test-project02:
      + added project to organization 685489917344.
      + added gcp-tools@ltk-gcp-tools.iam.gserviceaccount.com as project owner.

   * alienewbshop-test-project03:
      + added project to organization 685489917344.
      + added gcp-tools@ltk-gcp-tools.iam.gserviceaccount.com as project owner.
```