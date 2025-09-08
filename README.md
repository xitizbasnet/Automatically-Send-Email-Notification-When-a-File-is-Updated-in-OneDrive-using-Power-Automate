# 📤 Automatically Send Email Notification When a File is Updated in OneDrive using Power Automate

This guide provides step-by-step instructions to create an **automated email notification system** using **Power Automate**. The flow sends an email whenever a new file is added to a specific OneDrive folder — ideal for collaborative team environments such as IT departments.

---

## 🔧 Prerequisites

* A Microsoft 365 account with access to **OneDrive for Business**.
* Access to **Power Automate**: [https://make.powerautomate.com](https://make.powerautomate.com)
* An existing or new OneDrive folder for monitoring.

---

## 📁 Step 1: Prepare the OneDrive Folder

1. Log in to your OneDrive for Business account.
2. Create a new folder.
   📂 **Example folder name**: `IT Shared Documents`

---

## ⚙️ Step 2: Create the Power Automate Flow

1. Navigate to Power Automate:
   🔗 [https://make.powerautomate.com](https://make.powerautomate.com)

2. Click on **+ Create** from the left navigation menu.

3. Select **Automated Cloud Flow**.

4. Configure the flow:

   * **Flow Name**: `Automated Mail Flow to IT Shared Documents`
   * **Trigger**: Search and select **When a file is created (OneDrive for Business)**

5. Click **Create**.

---

## 🧩 Step 3: Configure the Trigger

After creation, you’ll be taken to the flow design page:

1. You may see a warning: ⚠️ *"Invalid parameters"* — this is expected.
2. Under the **Folder** field:

   * Click the folder icon.
   * Select your previously created folder: `/IT Shared Documents`
3. Click **Show advanced options** and configure:

   * **Include subfolders**: `Yes`
   * **Infer Content Type**: `Yes`

---

## ✉️ Step 4: Add the Email Notification Action

1. Click on the **+ New step** button.

2. Choose **Add an action**.

3. Search for: `Send an email (V2)`

   * Make sure it’s under **Office 365 Outlook**.

4. Fill in the email fields:

   * **To**: `Xitizbasnet@gmail.com`
   * **Subject**: `File Created - /File Name in IT Shared Documents`
   * **Body**:

     ```
     Dear Account Holder,

     This is to inform you that a new file has been created: "/File Name" in the IT Shared Documents folder.

     The file is attached here: /File content

     Please check it out.

     Thank you.
     ```

5. Click **Show advanced options** to add an attachment:

   * **Attachments Name – 1**: `/File Name`
   * **Attachments Content – 1**: `/File Content`

---

## 💾 Step 5: Save and Test

1. Click **Save** to finalize the flow.
2. To test:

   * Upload a Word document to the `/IT Shared Documents` folder.
   * Wait 2–3 minutes.
   * You should receive an email notification with the file attached.

---

## ✅ Success

You’ve now successfully created and tested a Power Automate flow that sends email alerts when new files are added to your shared OneDrive folder.

---

## 📬 Contact

For any issues or further customization, feel free to reach out.

---
 
