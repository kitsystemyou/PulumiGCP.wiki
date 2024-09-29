# At first
## install gcloud
[Document](https://cloud.google.com/sdk/docs/install?hl=ja#deb)

```
# Debian/Ubuntu
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates gnupg curl
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
sudo apt-get update && sudo apt-get install google-cloud-cli
```

Install other package if you need.
e.g. `google-cloud-cli-app-engine-go`

## Authentication
```
gcloud auth application-default login
```

Login with Google Account bind the GCP Project After browser open.

## Create SA(Service Account)
and create iam policy and bind them.

```
> gcloud iam service-accounts create pulumi-test-sa --project {project_id}
Created service account [pulumi-test-sa].

> gcloud projects add-iam-policy-binding {project_id} --member='serviceAccount:pulumi-test-sa@gce-kubernetes-432911.iam.gserviceaccount.com' --role='roles/storage.admin'
Updated IAM policy for project [{project_id}].
bindings:
- members:
  - user:{email}
  role: roles/owner
- members:
  - serviceAccount:pulumi-test-sa@{project_id}.iam.gserviceaccount.com
  role: roles/storage.admin
etag: BwYgCVJlx0Q=
version: 1
```