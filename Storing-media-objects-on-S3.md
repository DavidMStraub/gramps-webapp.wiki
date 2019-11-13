Gramps family trees often have a large number of media objects associated to them: photos, scanned documents, and so on. To cope with large media collections and possibly limited storage from the hosting provider, the app can store all media objects on Amazon S3 cloud storage. This wiki page describes how to set it up.

## Obtaining access keys and setting permissions

In the AWS IAM management console, a user has to be created and granted the following permissions: read, write, create bucket, list all objects in a bucket. We require the access key and secret of this user and store them as environment variables:

```bash
export AWS_ACCESS_KEY_ID=my_access_key
export AWS_SECRET_ACCESS_KEY=my_secret
```

## Uploading all media objects

To upload all media objects in a database, use the following command:

```bash
python3 -m gramps_webapp app -O 'My Family Tree' s3 --bucket my_bucket_name upload
```

The bucket will be created if it doesn't exist yet. Repeating this command at a later stage will upload only new media objects.

## Running the app

Assuming all objects have been uploaded and the AWS environment variables set, the app can be run as usual after setting the bucket name as environment variable:

```bash
export GRAMPS_S3_BUCKET_NAME=my_bucket_name
```
The presence of this variable will make the backend switch to S3 rather than local media objects.