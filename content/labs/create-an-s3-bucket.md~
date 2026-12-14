{
   "date": "2026-12-09T20:17:28-06:00",
   "draft": false,
   "title": "Create an S3 Bucket"
}
## Contents

- [Lab Overview](#lab-overview)
- [Step-by-step Instructions](#step-by-step-instructions)
  - [Navigate to the S3 Dashboard](#navigate-to-the-s3-dashboard)
  - [Configure the S3 Bucket](#configure-the-s3-bucket)
  - [Upload the HTML document](#upload-the-html-document)
  - [Test your website](#test-your-website)
- [Lab Teardown](#lab-teardown)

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

1. For **Region**, choose the AWS Region where you want the bucket to reside.

*Note: Learner Lab regions will be limited to **us-east-1**.*

2. Ensure **General Purpose** is selected.
3. For **Bucket namespace**, select **Account Regional namespace (recommended)**.

*Note: Selecting **Global Namespace** will require your Bucket name to be unique across all global buckets in AWS. Selecting Account Regional namespace ensures that names need only be unique across your account.*

4. For **Bucket name**, enter a Domain Name System (DNS)-compliant name for your new bucket.

- The name must be between 3 and 63 characters.
- The name must be unique.
- The name must only contain lowercase characters.
- The name must start with a letter or number.
- The name must be between 3 and 63 characters long.

*Note: A bucket name cannot be changed after it is created. Choose a name that is appropriate to the data that will be stored on it as the name is visible in the URL that points to the objects within it.*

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

1. Right-click the following link, and then choose **Save link as...**: [index.html](https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-100-ACCAIC-1-91563/02-lab-4.2-S3/s3/index.html)
2. Save the file to your computer.
3. Back in the bucket details page, select the **Objects** tab.
4. Click the **Upload** button to navigate to the upload page.
5. To upload the file, do the following:
    - Click **Add files**.
    - Select the **index.html** file you downloaded previously.
    - You can also drag the file to the drop box on the top of the page to upload.
6. Scroll down and expand the **Properties** section.
7. Select **Specify a storage class**.
8. For **Select a storage class**, select **Standard**.
9. Scroll to the bottom of the page and click **Upload**.
10. Click **Close** to return to the bucket detail page.

*Note: The index.html file should now appear in the **Objects** list.*

### Test your website

1. Select the **Properties** tab.
1. Scroll down to the **Static web hosting** section at the bottom of the page.
2. Click **Edit** to open the **Edit static wesbite hosting** configuration page..
3. Select **Enable**.
4. Ensure **Host a static website** is selected.
4. In the **Index document** text box, enter `index.html`
5. Click **Save changes**.
6. Scroll down to the **Static website hosting** section again, and click the **Bucket website endpoint** link.

The **Hello World** webpage should display. You have successfully hosted a static website using an S3 bucket!

## Lab Teardown

Congratulations! You have completed the lab. Please stop your instance as shown in the [Learner Lab Guide](/posts/learner-lab-guide/).

1. Log out of the AWS Management Console.
    - In the upper-right corner of the page, choose your user name. Your user name begins with **voclabs/user**.
    - Choose **Sign out**.
2. Choose **End Lab** at the top of this page, and then select **Yes** to confirm that you want to end the lab.
