To deploy updates to this application, you must have access to the [LAS Openshift application](https://console-openshift-console.apps.nimbus.las.iastate.edu/). You can access this via the Okta dashboard. If you do not have access to this, you can request access from university IT.

The frontend and backend aspects of the application can each be deployed independently. Generally, it is best to deploy the backend first if both parts need to be redeployed.

## Deploying the backend

From the **Topology** page in Openshift, click on the sop-git-backend application. Under the **Resources** tab, click on **Start Build** to deploy the backend service from the **main branch** in GitHub.


## Deploying the frontend

From the **Topology** page in Openshift, click on the sop-git-frontend application. Under the **Resources** tab, click on **Start Build** to deploy the frontend service from the **main branch** in GitHub.

### Troubleshooting

**Failed to pull Docker container**

> error: build error: failed to pull image: After retrying 2 times, Pull image still failed due to error: Error determining manifest MIME type for

ISU has a shared rate limit across all LAS applications for how many times Docker images can be accessed. If you get this error, you will have to wait a while (20 mins to a couple of hours) and try again.


**Failed to clone repository**

If this repository changes to Private, you will need to update the URL in Openshift to use the ssh cloning method instead of the HTTPS method. You will also need to add an authentication key. Since the repository is currently public, no authentication key is currently stored in Openshift. 