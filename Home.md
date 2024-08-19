### Documentation Report: Setting Up Self-Hosted GitHub Actions Runners on Kubernetes Using GitHub Actions Runner Controller

#### **Introduction**
This report details the process of setting up self-hosted GitHub Actions runners on a Kubernetes cluster using the GitHub Actions Runner Controller. The setup was performed on an AWS EKS cluster, leveraging a Personal Access Token (PAT) for GitHub API access and an IAM user role for managing permissions. The aim was to create a scalable and manageable CI/CD pipeline environment that could handle GitHub Actions workflows.

#### **Setup Process**

##### 1. **Repository Access**
- **Objective:** Fork one of the HNG boilerplates into a newly created GitHub organization.
- **Steps:**
  - Created a GitHub organization named `[Hng-organization]`.
  - Forked the java boilerplate repository into this organization to ensure access to the codebase for setting up CI/CD workflows.

##### 2. **Kubernetes Cluster Setup**
- **Objective:** Use an existing Kubernetes cluster (AWS EKS) for deploying the GitHub Actions Runner Controller.
- **Steps:**
  - Configured AWS CLI with appropriate IAM credentials.
  - Created an EKS cluster using `eksctl`:
    ```bash
    eksctl create cluster --name Hng-cluster --region us-west-1 --nodes 5 --nodegroup-name standard-workers
    ```
  - Ensured the cluster was up and running with `kubectl` configured for access.

##### 3. **Install GitHub Actions Runner Controller**
- **Objective:** Install the GitHub Actions Runner Controller on the EKS cluster.
- **Steps:**
 - Install the Helm chart for ARC:
   ```bash
     helm install arc \
       --namespace runner \
       oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller
   ```

##### 4. **Configure GitHub Actions Runners**
- **Objective:** Set up a runner scale set that can automatically scale based on the number of workflows running.
- **Steps:**
  - Install the runner scale set using Helm:
    ```bash
     helm install github-actions \
         --namespace runner \
         --set githubConfigUrl=https://github.com/Hng-organization/Hng_kubernetes \
         --set githubConfigSecret.github_token=GITHUB_PAT \
          oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set

  - Verify the installation:
    ```bash
       helm list -A
    ```

##### 6. **Verify Runner Registration**
- **Objective:** Ensure the runners are correctly registered with the GitHub repository.
- **Steps:**
  - Verified that the runners appeared in the repository's "Actions" settings under "Self-hosted runners."
  - Confirmed that the runners were in a ready state, waiting for jobs.

![HNG-2](https://github.com/user-attachments/assets/0ea46fca-55b6-460e-870d-eda0befb358d)

#### **Testing and Validation**

##### 7. **Created and Ran Workflows using runner scale sets**
- **Objective:** Created and ran a workflow in the GitHub repository to use the configured runner scale sets.
- **Steps:**
  - Created a workflow file in your repository with the runs-on value matching the installation name(github-actions) :
    ```bash
    name: Actions Runner Controller Demo
    on:
      workflow_dispatch:

    jobs:
      Explore-GitHub-Actions:
        runs-on: arc-runner-set
        steps:
           - run: echo "🎉 This job uses runner scale set runners!"
    ```

![HNG-1](https://github.com/user-attachments/assets/036910d3-5a0c-462c-a0fe-490dd4839325)

  - Pushed changes to the repository to trigger the workflow.
  - Verified successful workflow execution using the self-hosted runners.

##### 8. **Monitor and Debug**
- **Objective:** Monitor the performance and debug any issues with the runners.
- **Steps:**
  - Used `kubectl logs` to monitor runner pods.
  - Checked for any errors or issues in the logs and resolved them promptly.

##### 9. **Scalability Testing**
- **Objective:** Ensure that the runners scale based on the number of workflows.
- **Steps:**
  - Simulated multiple workflow triggers to test auto-scaling.
  - Observed that additional runner pods were created as needed, ensuring scalable processing of workflows.

#### **Issues Faced and Resolutions**

1. **Issue:** Delays in runner registration with GitHub.
   - **Resolution:** Adjusted the network configuration in EKS to ensure stable connectivity with GitHub's API.

2. **Issue:** Insufficient permissions for the IAM role.
   - **Resolution:** Updated the IAM role policy to include necessary EKS management and S3 access permissions.

3. **Issue:** Scaling issues with the runners during high workload.
   - **Resolution:** Increased the resource limits for the runner pods and fine-tuned the autoscaling settings.

#### **Conclusion**

The self-hosted GitHub Actions runners were successfully set up and configured on the AWS EKS cluster using the GitHub Actions Runner Controller. The runners were verified to process workflows correctly and scale based on demand. The process demonstrated proficiency in managing Kubernetes-based CI/CD environments and highlighted the importance of careful configuration and monitoring to ensure smooth operation.

#### **Deliverables**

- **Kubernetes Manifests:** Attached YAML files for the Runner Controller and Runner Deployment.
- **Documentation:** This report serves as detailed documentation of the setup process.
- **Workflow Examples:** Example GitHub Actions workflows used in testing.
- **Verification:** Screenshots and logs from successful workflow runs are included.

---

This setup ensures a robust, scalable CI/CD pipeline environment, crucial for the successful execution of complex workflows in the HNG internship program.
