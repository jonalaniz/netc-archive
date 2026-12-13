{
   "date": "2026-12-09T20:17:28-06:00",
   "draft": true,
   "title": "Create an S3 Bucket"
}
## Contents

- [Lab Overview](#lab-overview)
- [Step-by-step Instructions](#step-by-step-instructions)
  - [Access the AWS Management Console](#access-the-aws-management-console)
  - [Task 1. Create an S3 bucket](#task-1-create-an-s3-bucket)
  - [Task 2. Add a bucket policy to make the content publicly available](#task-2-add-a-bucket-policy-to-make-the-content-publicly-available)
  - [Task 3. Upload an HTML document](#task-3-upload-an-html-document)
  - [Task 4. Test your website](#task-4-test-your-website)
- [Lab Complete](#lab-complete)

## Lab Overview

In this Lab, you will create an Amazon Simple Storage Service (Amazon S3) bucket to host a static website.

*A **static website** is fixed and displays the same content for each user. In contrast, a **dynamic website** uses a server-side framework to provide user interaction and display dynamic content.*

## Step-by-step Instructions

Log in to your AWS Academy Learner Lab Canvas page and launch your AWS instance (see the [Learner Lab Guide](/posts/learner-lab-guide/) if you need help).

### Navigate to the S3 Dashboard

1. From the AWS Console, navigate to the S3 dashboard by clicking the the **Services** button on the top left > **Storage** > **S3**.
2. Click **Create bucket** to open the setup page.

*Tip: You can also search for ***S3*** in the top search bar.*

### Configure the S3 Bucket

*Configure your new S3 bucket using the following settings:*

#### General configuration

1. Ensure **General Purpose** is selected.
2. For **Bucket namespace**, select **Account Regional namespace (recommended).

*Note: Selecting **Global Namespace** will require your Bucket name to be unique across all global buckets in AWS. Selecting Account Regional namespace ensures that names need only be unique across your account.*

3. For **Bucket name**, enter a Domain Name System (DNS)-compliant name for your new bucket.

- The name must be between 3 and 63 characters.
- The name must be unique.
- The name must only contain lowercase characters.
- The name must start with a letter or number.
- The name must be between 3 and 63 characters long.

*Note: A bucket name cannot be changed after it is created. Choose a name that is appropriate to the data that will be stored on it as the name is visible in the URL that points to the objects within it.*

4. For **Region**, choose the AWS Region where you want the bucket to reside.

*Note: Learner Lab regions will be limited to **us-east-1**.*

5. Uncheck the **Block all public access** box because you want to be able to test if the website is working.

*Note: A warning message similar to **Turning off block all public access might result in this bucket and the objects within becoming public** appears below the security setting you deselected. Check the box to acknowledge the warning.*

7. Click **Create bucket** at the bottom of the page, you should be taken to the bucket detail page.

#### Add a bucket policy to make the content publicly available

1. Note the name bucket name on the top left of the page. You will need this for step 4.
2. From the bucket detail page, select the **Permissions** tab.
3. Scroll down to the the **Bucket policy** section, click **Edit**.
4. Bucket policies are written in JSON. Copy and paste the JSON file below to grant public read access for the objects in your bucket.

*Note: Ensure that you replace **example-bucket** in the text below with the name of your S3 bucket.*

```json
{
    "Version":"2012-10-17",
    "Statement":[
        {
            "Sid":"PublicReadGetObject",
            "Effect":"Allow",
            "Principal":"*",
            "Action":[
                "s3:GetObject"
            ],
            "Resource":[
                "arn:aws:s3:::example-bucket/*"
            ]
        }
    ]
}
```

5. Select **Save changes**.

### Upload the HTML document

In this task, you upload an HTML document to your new bucket.

16. Open the context menu (right-click) for the following link, and then choose **Save link as**: [index.html](https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-100-ACCAIC-1-91563/02-lab-4.2-S3/s3/index.html)
17. Save the index.html file to your local computer.
18. In the console, choose the **Objects** tab.
19. Upload the index.html file to your bucket.
    - Choose **Upload**.
    - Drag and drop the index.html file onto the upload page.
    - As an alternative, choose **Add files**, navigate to the file, and choose **Open**.
20. Expand the **Properties** section.

This section lists the storage classes that are available in Amazon S3. You will learn more about storage classes later, but take a minute to review them now.

Ensure that the **Standard** storage class is selected.

21. At the bottom of the page, choose **Upload**.
22. Choose **Close**.

The index.html file appears in the **Objects** list.

### Task 4. Test your website

26. Select the **Properties** tab, and scroll down to the **Static website hosting** section.
27. Choose **Edit**.
28. Select **Enable**.
29. In the **Index document** text box, enter `index.html`
30. Select **Save changes**.
31. Scroll down to the **Static website hosting** section again, and copy the **Bucket website endpoint** URL to your clipboard.
32. Open a new tab in your web browser, paste the URL you just copied, and press **Enter**.

The **Hello World** webpage should display. You have successfully hosted a static website using an S3 bucket!

## Lab Complete

Congratulations! You have completed the lab.

33. Log out of the AWS Management Console.
    - In the upper-right corner of the page, choose your user name. Your user name begins with **voclabs/user**.
    - Choose **Sign Out**.
34. Choose **End Lab** at the top of this page, and then select **Yes** to confirm that you want to end the lab.
