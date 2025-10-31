 ## ****Jenkins Multi-Job Pipeline Documentation****

This document provides a **detailed and visually rich guide** to install, configure, and set up Jenkins on an **AWS EC2 instance**. 

---

## **Step 1: Create EC2 Instance and Open Port 8080**

* Launch a new **EC2 instance** (Ubuntu 22.04 recommended).
* Open **port 8080** in the **security group** to allow Jenkins web access.
* Also, ensure **port 22 (SSH)** is open for terminal access.

<img width="1919" height="808" alt="Image" src="https://github.com/user-attachments/assets/fdcfce7d-575d-4d61-a569-8a411855467f" />

<img width="1919" height="782" alt="Image" src="https://github.com/user-attachments/assets/a3cd10c6-7d0a-4766-8156-b6cc5ab1ad29" />

<img width="1919" height="760" alt="Image" src="https://github.com/user-attachments/assets/0478b0ac-a0bb-49c5-9236-4ed5eace78eb" />

---

## **Step 2: Connect to the EC2 Instance via SSH**

Once your instance is running, copy the SSH command from the EC2 console and connect to your terminal.

```bash
ssh -i <your-key>.pem ubuntu@<public-ip>
```

<img width="1469" height="403" alt="Image" src="https://github.com/user-attachments/assets/9123d853-95bd-42ee-9077-1d56fabbfbfc" />

---

## **Step 3: Check and Install Java**

Jenkins requires Java to run. Check if Java is installed:

```bash
java -version
```

If not installed, install the latest Java version:

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
```

<img width="1462" height="750" alt="Image" src="https://github.com/user-attachments/assets/5138a20b-eb78-4107-9cfb-459063cd9cb2" />

<img width="1467" height="212" alt="Image" src="https://github.com/user-attachments/assets/67e9f869-aba2-4bf3-9848-5c7471d7cd0b" />

---

## **Step 4: Install Jenkins (Using Debian GPG Key Method)**

Jenkins cannot be installed directly from Ubuntu’s default repository because it is an open-source Debian-distributed system.

To install Jenkins, follow the official **Long Term Support (LTS)** version guide.

### **Add the Jenkins GPG Key and Repository:**

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
```

### **Update and Install Jenkins:**

```bash
sudo apt update
sudo apt install jenkins -y
```

<img width="1918" height="876" alt="Image" src="https://github.com/user-attachments/assets/aaab1920-2e17-4e87-b66d-1210857472ce" />

<img width="1469" height="606" alt="Image" src="https://github.com/user-attachments/assets/e592b388-cc82-458c-8ece-c58d90f4c8f2" />

<img width="1469" height="744" alt="Image" src="https://github.com/user-attachments/assets/e53e4161-94e5-441f-afe5-34c59e5e8561" />

---

## **Step 5: Enable, Start, and Check Jenkins Status**

After installation, enable Jenkins to start automatically on boot and verify its status:

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
```

<img width="1458" height="733" alt="Image" src="https://github.com/user-attachments/assets/7ebc6d14-0d35-495e-ad89-76a04efa3781" />

---

## **Step 6: Verify Port 8080 is Open**

Check if Jenkins is running on port 8080 using the following command:

```bash
sudo apt install net-tools -y
sudo netstat -ntpl
```

<img width="1466" height="271" alt="Image" src="https://github.com/user-attachments/assets/1422f727-13f9-4c0a-bd8e-2a19735b5a31" />

---

## **Step 7: Access Jenkins Dashboard**

Open your browser and go to:

```
http://<your-public-ip>:8080
```

You will see the **Jenkins initial setup screen**.

<img width="1232" height="868" alt="Image" src="https://github.com/user-attachments/assets/ee78f044-606b-415a-ab11-a5987c172433" />

---

## **Step 8: Retrieve Jenkins Administrator Password**

To unlock Jenkins, retrieve the admin password using this command:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

<img width="1474" height="412" alt="Image" src="https://github.com/user-attachments/assets/b2b9d3c1-5c6b-43a7-bc0e-bbae78057b21" />

Paste the password into the Jenkins unlock page and click **Continue**.

---

## **Step 9: Install Suggested Plugins**

Select **Install suggested plugins** when prompted.

<img width="1232" height="656" alt="Image" src="https://github.com/user-attachments/assets/0c063026-ee06-4bab-a3b6-d25980c32918" />

<img width="1241" height="847" alt="Image" src="https://github.com/user-attachments/assets/4716c3e1-19bb-4e0a-88e3-150b3e2c64bd" />

---

## **Step 10: Create Admin Credentials and Configure Instance**

Once plugin installation is complete, create an admin account with credentials and proceed.

<img width="1917" height="942" alt="Image" src="https://github.com/user-attachments/assets/ec4c139b-340d-4666-8bd8-4eae5ecb3134" />

Then Jenkins will show the instance configuration URL — confirm and continue.

<img width="1245" height="850" alt="Image" src="https://github.com/user-attachments/assets/1424b279-31a4-46b9-8daf-08a9943d3761" />

---

## **Step 11: Explore Jenkins Dashboard**

Once Jenkins setup is complete, you will be redirected to the main Jenkins dashboard.

## **Step 13: Create a New Jenkins Job**

1. Go to **Dashboard → New Item**.
2. Select **Freestyle Project**.
3. Provide a name and description.
4. Select **SCM as None** for now.

<img width="1919" height="743" alt="Image" src="https://github.com/user-attachments/assets/1637db76-5faf-4bb9-b774-6cf32be73c55" />

## **Step 14: Create Jobs — Pipeline Stages**

1st Job — Cloning Code from GitHub
Create a Freestyle Project named Clone-Job.
In Build Triggers, select GitHub hook trigger for GITScm polling.
This allows Jenkins to trigger builds automatically whenever a code change is pushed to GitHub via a webhook.
Configure the Repository URL under Source Code Management (Git).
Save the job and Build Now to verify successful cloning.
Review the Console Output to confirm code cloning

<img width="1915" height="793" alt="Image" src="https://github.com/user-attachments/assets/7a65e6fa-30c5-4a7b-9668-537245ba2eb3" />

<img width="1915" height="906" alt="Image" src="https://github.com/user-attachments/assets/a5e4619e-bcd4-4d71-aa6b-af60e9985d38" />

<img width="1919" height="697" alt="Image" src="https://github.com/user-attachments/assets/8f21ef91-4b74-4aa5-ac1d-2400762c795d" />

<img width="1919" height="898" alt="Image" src="https://github.com/user-attachments/assets/475a2d60-1203-41a7-b33d-926c5d96fd22" />

<img width="1919" height="491" alt="Image" src="https://github.com/user-attachments/assets/2df19ad2-04ab-4ba6-91bc-5fd1a8ec5c44" />

<img width="1485" height="730" alt="Image" src="https://github.com/user-attachments/assets/430ac346-2f9a-4b44-82d3-3bc810a59963" />

<img width="1919" height="838" alt="Image" src="https://github.com/user-attachments/assets/d18575a7-69ae-439c-81ed-b60f70f3267e" />

## **Step 15: 2nd Job — Testing the Code**

Create a new Freestyle Project named Test-Job.
In the Build Triggers section, choose Build after other projects are built.
Enter Clone-Job as the upstream project.
This ensures the test job runs automatically after the clone job completes successfully.
Add a build step to perform testing or validation tasks.
Save and build to verify chaining between jobs.

<img width="1919" height="897" alt="Image" src="https://github.com/user-attachments/assets/c37c99c5-b5a1-4e2b-ace2-c512644de4d3" />

<img width="1919" height="797" alt="Image" src="https://github.com/user-attachments/assets/0081c4de-4a99-41e5-b3ae-aec962f40bbe" />

<img width="1919" height="873" alt="Image" src="https://github.com/user-attachments/assets/cdd0c032-9cb8-408e-b44b-01820c0bf9ce" />

<img width="1919" height="700" alt="Image" src="https://github.com/user-attachments/assets/fe510da2-7418-453c-a392-f4c8a125ba1f" />

## **Step 16: 3rd Job--Build Job**

Create another Freestyle Project named Build-Job.
In the Build Triggers, select Build after other projects are built.
Mention Test-Job as the upstream project.
Add necessary build steps (for example, compiling the code or packaging).
Build and verify successful job chaining. 

<img width="1909" height="915" alt="Image" src="https://github.com/user-attachments/assets/924eced6-0e0a-4608-91ce-9b002e6826df" />

<img width="1919" height="739" alt="Image" src="https://github.com/user-attachments/assets/93a81a9d-32d3-4389-808c-cb9ea321461d" />

<img width="1919" height="810" alt="Image" src="https://github.com/user-attachments/assets/9098be24-1415-4d24-9e6c-0c66410d6b5e" />

<img width="1919" height="678" alt="Image" src="https://github.com/user-attachments/assets/ee913dbb-fc4a-41e6-bef7-a42000857cfe" />

## **Step 17: 4th Job--Deploy Job**

Create the final Freestyle Project named Deploy-Job.
In Build Triggers, set it to Build after other projects are built and mention Build-Job as the upstream.
Save and build to confirm successful deployment flow.

<img width="1919" height="906" alt="Image" src="https://github.com/user-attachments/assets/842d3159-cc83-4688-88d4-c56069f06a78" />

<img width="1919" height="896" alt="Image" src="https://github.com/user-attachments/assets/80fe1a1d-d35f-496c-a862-b73c2e7d7bd8" />

<img width="1919" height="899" alt="Image" src="https://github.com/user-attachments/assets/8938e4dd-066e-4100-a6e8-f8107a8d4913" />

## **Step 18: Install Required Plugins**

Install the following plugins for pipeline visualization and GitHub integration:
Build Pipeline Plugin
Pipeline Stage View Plugin
GitHub Plugin
GitHub Webhook Plugin

<img width="1914" height="513" alt="Image" src="https://github.com/user-attachments/assets/0a594eca-9aef-4ff0-bd2a-e2d05ae732be" />

<img width="1919" height="738" alt="Image" src="https://github.com/user-attachments/assets/bac13b94-b839-48c8-ac9e-b125cbea33b2" />

## **Step 19: Create a New Build Pipeline**

Go to Dashboard → New Item → Build Pipeline View.
Give a name and select Build Pipeline View type.
Configure the first job as the initial pipeline job (Clone-Job).
Click OK and view your full pipeline flow.

<img width="1919" height="772" alt="Image" src="https://github.com/user-attachments/assets/db7c62d4-5a7a-497f-8836-0cda87d76fcd" />

<img width="1899" height="901" alt="Image" src="https://github.com/user-attachments/assets/b6a722fd-a91c-42ce-8588-b5ea25898fe4" />

<img width="1919" height="401" alt="Image" src="https://github.com/user-attachments/assets/80401190-2680-4876-b1f2-24ec32fd16b0" />

<img width="1919" height="663" alt="Image" src="https://github.com/user-attachments/assets/04a3ce3a-9806-4d7e-9593-dd5023bc5687" />

You can now visualize the upstream and downstream job relationships.

<img width="1919" height="566" alt="Image" src="https://github.com/user-attachments/assets/cc7e0115-0c87-4da6-9ae1-1ec4016728f4" />

<img width="1919" height="617" alt="Image" src="https://github.com/user-attachments/assets/1a7ab750-a5f5-4779-b919-58392cc58f86" />

<img width="1909" height="633" alt="Image" src="https://github.com/user-attachments/assets/ca48d3ea-90e8-442b-ac3d-ecc12570a35f" />

<img width="1918" height="569" alt="Image" src="https://github.com/user-attachments/assets/1bab817c-6bc6-4e8d-baf3-c33d35b71a41" />

## **Step 20: GitHub Webhook Integration**

Go to your GitHub repository → Settings → Webhooks → Add Webhook.
In the Payload URL, enter your Jenkins server URL followed by /github-webhook/.
Choose application/json as content type and select Just the push event.
Save the webhook.

<img width="1919" height="931" alt="Image" src="https://github.com/user-attachments/assets/35e4bafe-77e7-4d75-b4d5-a78d783d0a1d" />

## **Step 21: Pipeline Flow**

The complete automated Jenkins pipeline flow works as follows:
GitHub Commit → Clone Job → Test Job → Build Job → Deploy Job
This ensures a fully automated CI/CD process triggered by code changes in GitHub.

<img width="1919" height="889" alt="Image" src="https://github.com/user-attachments/assets/163fc91a-93f1-4f50-a2ce-426db5150875" />


