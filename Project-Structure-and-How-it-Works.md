## Explanation of Components

The SRE Learning Platform consists of several key components, each playing a vital role in providing a comprehensive learning experience. Here's an overview of the main directories and their purposes:

1. **tasks Folder**
   - Contains the labs and mock exams for different certifications (CKA, CKS, CKAD, EKS, LFCS).
   - Organized by certification and task type (labs or mock exams).

2. **terraform Folder**
   - Manages infrastructure as code using Terraform and Terragrunt.
   - Contains configurations for setting up the required cloud resources on AWS.
   - Organized into modules and environments to ensure modularity and reusability.

3. **docker Folder**
   - Contains Docker configurations for various components of the platform.
   - Includes Dockerfiles and build scripts for setting up and running containers.
   - Organized by different services and tools used in the platform.

4. **docs Folder**
   - Contains documentation files.
   - Includes guides, common issues, tips, and other resources to help users navigate and utilize the platform effectively.

5. **Makefile**
   - A powerful automation tool that simplifies the execution of common tasks.
   - Includes commands for running tests, setting up the environment, cleaning up resources, and more.

## Flow of the Project

Understanding how these components interact is crucial for effectively using the platform. Here's a high-level overview of the project's workflow:

1. **Setup Environment**
   - Configure AWS credentials and permissions.
   - Set up local tools (Terraform, Docker, AWS CLI, etc.).
   - Initialize the project environment by creating necessary S3 buckets and updating `terragrunt.hcl`.

2. **Run Mock Tests or Labs**
   - Use the Makefile to run specific tasks for different certifications.
   - Example command: `TASK=01 make run_cks_mock` to run a CKS mock test.
   - Verify the setup and ensure all resources are correctly provisioned.

3. **Customize Infrastructure**
   - Modify Terraform and Terragrunt configurations to tailor the infrastructure to specific needs.
   - Adjust instance types, resource allocations, and other settings as required.

4. **Manage Resources**
   - Use the Makefile to clean up resources after tasks are completed.
   - Ensure efficient use of AWS resources by requesting quota increases or using spot fleets.

5. **Review and Analyze Results**
   - Access logs and output from the tasks to evaluate performance and identify areas for improvement.
   - Utilize provided solutions and documentation to understand and rectify any issues encountered during the tasks.

## Detailed Explanation of Each Component

**tasks Folder:**
- **Structure:** Organized by certification (CKA, CKS, CKAD, EKS, LFCS) and task type (labs, mock exams).
- **Contents:** Each certification has subfolders for different tasks, containing scripts, configurations, and instructions.
- **Customization:** Users can add new tasks or modify existing ones to suit their learning needs.

**terraform Folder:**
- **Structure:** Divided into modules (reusable infrastructure components) and environments (specific configurations for different tasks).
- **Contents:** Includes Terraform scripts, variables, and Terragrunt configurations.
- **Customization:** Users can adjust instance types, resource allocations, and other settings to fit their specific requirements.

**docker Folder:**
- **Structure:** Contains Docker configurations for different services used in the platform.
- **Contents:** Dockerfiles, build scripts, and application code for setting up and running containers.
- **Customization:** Users can modify Dockerfiles and build scripts to add new tools or services.

**docs Folder:**
- **Structure:** Organized by different types of documentation (guides, common issues, tips).
- **Contents:** Markdown files providing detailed information and instructions.
- **Contribution:** Users are encouraged to add or update documentation to help the community.

**Makefile:**
- **Purpose:** Simplifies the execution of common tasks by providing a set of predefined commands.
- **Usage:** Includes commands for setting up the environment, running tasks, cleaning up resources, and more.
- **Customization:** Users can add new commands or modify existing ones to automate additional tasks.
