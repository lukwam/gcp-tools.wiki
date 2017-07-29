If users in your domain created GCP projects before the [introduction of the Organization resource](https://cloudplatform.googleblog.com/2016/10/whats-new-with-Google-Cloud-Resource-Manager-and-other-IAM-news.html), you may have projects that are owned by your G Suite users but which are not part of your [Organization](https://cloud.google.com/resource-manager/docs/creating-managing-organization).

The **[import_projects.py](https://github.com/lukwam/gcp-tools/blob/master/import_projects.py)** script will handle the following:
1. Retrieve a list of users in your G Suite domain.
2. For each user, retrieve a list of GCP projects that the user can see.
3. Identify active projects that are 1) owned a domain user and 2) are not part of an organization.
4. Display a list of projects to be added to the organization.
5. Ask for confirmation to proceed.
6. Add a service account as an owner of each project.
7. Add each project to the organization.

## Authentication
This script cannot use the [Application Default Credentials](https://developers.google.com/identity/protocols/application-default-credentials#callingpython), because it needs access to do the following things:
* use a [Super Admin account](https://support.google.com/a/answer/2405986) to get all users from your G Suite domain ([Admin SDK Directory API](https://developers.google.com/admin-sdk/directory/v1/guides/manage-users#get_all_users))
* use each user account to view/update projects ([Cloud Resource Manager API](https://cloud.google.com/resource-manager/reference/rest/))

Instead, we must use a [service account](https://developers.google.com/identity/protocols/OAuth2ServiceAccount).

### Configure Service Account
1. [Create a service account](https://developers.google.com/identity/protocols/OAuth2ServiceAccount#creatinganaccount).
2. Save the service account JSON file as `gcp-tools/serviceaccount.json`.
3. Enable the following APIs in the [cloud console](https://console.cloud.google.com/apis/dashboard):  
  * [Admin SDK](https://console.cloud.google.com/apis/api/admin.googleapis.com/overview)  
  * [Google Cloud Resource Manager API](https://console.cloud.google.com/apis/api/cloudresourcemanager.googleapis.com/overview)  
4. [Delegate domain-wide authority](https://developers.google.com/identity/protocols/OAuth2ServiceAccount#delegatingauthority) to the service account
5. Grant the service account the following scopes in G Suite:  
    https://www.googleapis.com/auth/admin.directory.user,  
    https://www.googleapis.com/auth/cloud-platform  
6. Add the service account as a **Project Creator** on your organization resource.


## Example Run
```
> ./run.sh import_projects.py google@mydomain.com
Retrieving users from Google Admin SDK Directory API...
Found 13 users in domain.

Scanning all users for projects without a parent...
  karlsson@mydomain.com:
    * MyDomain Test Project 1: mydomain-test-project01 [367391543796] (ACTIVE)
    * MyDomain Test Project 2: mydomain-test-project02 [746509631927] (ACTIVE)
    * MyDomain Test Project 3: mydomain-test-project03 [216921026845] (ACTIVE)

Found 3 projects to import:
   * mydomain-test-project01 (karlsson@mydomain.com)
   * mydomain-test-project03 (karlsson@mydomain.com)
   * mydomain-test-project02 (karlsson@mydomain.com)

Preparing to move 3 projects into org: mydomain.com...
   ---> Are you sure you want to continue? [y/N]: y

Organization: mydomain.com [685481217344] (customer: C0392o3bz)

   * mydomain-test-project01:
      + added gcp-tools@ltk-gcp-tools.iam.gserviceaccount.com as project owner.
      + added project to organization 685481217344.

   * mydomain-test-project02:
      + added gcp-tools@ltk-gcp-tools.iam.gserviceaccount.com as project owner.
      + added project to organization 685481217344.

   * mydomain-test-project03:
      + added gcp-tools@ltk-gcp-tools.iam.gserviceaccount.com as project owner.
      + added project to organization 685481217344.

Done.
```