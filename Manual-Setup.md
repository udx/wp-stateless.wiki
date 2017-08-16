The WP-Stateless setup assistant will walk you through the process of creating a Google Cloud project, bucket, service account, and associated billing account. If you prefer to handle these manually, simply follow these instructions.

# Setup Process
1. Create Google Cloud Billing Account
2. Create Google Cloud Project
3. Create Google Cloud Bucket
4. Create Google Cloud Service Account
5. Configure WP-Stateless Settings

## 1. Create Google Cloud Billing Account

Every Google Cloud project needs an associated billing account, and it can be helpful to have this billing account in place before creating your project. Simply visit https://console.cloud.google.com/billing/create and follow the instructions.

If you are new to Google Cloud, you will be presented with a [$300 credit](https://cloud.google.com/free/) to spend over the next 12 months.

## 2. Create Google Cloud Project

With a billing account in place, visit the [Google Cloud Console](https://console.cloud.google.com/projectcreate) and create a project you want to be associated with the website you are working on.

## 3. Create Google Cloud Bucket

From within your project, visit *Storage > [Browser](https://console.cloud.google.com/storage/browser)* and click *[Create Bucket](https://console.cloud.google.com/storage/create-bucket)*.

## 4. Create Google Cloud Service Account

1. From within your project,  *IAM & Admin > [Service accounts](https://console.cloud.google.com/iam-admin/serviceaccounts/project)*.
2. Click *Create Service Account* and name it *wp-stateless*.
3. Set the role to *Storage > Storage Admin*.
4. Check *Furnish a new private key* and select *JSON* as the key type.
5. Open the JSON file and copy the contents into the *Service Account JSON* textarea within the WP-Stateless settings panel.

## 5. Configure WP-Stateless Settings