Merritt File download requests are handled by creating a [presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html) to the file in cloud storage.  This feature is implemented across each of the cloud storage providers utilized by Merritt.

File retrieval links in the Merritt User Interface make use of this retrieval mechanism.

Presigned URL's have an expiration time.  Once the expiration time has passed, a new presigned URL will need to be generated for access.

## File retrieval request
```
GET https://merritt.cdlib.org/api/presign-file/{ObjectArk}/{ObjectVersion}/{FilePath}
  {ObjectArk} - Url-encoded representation of the Object Ark containing the file to be retrieved
  {ObjectVersion} - Version number containing the file to be retrieved
  {FilePath} - Url-encoded representation of the path to the file within the object
```

## File retrieval response
```
Response Status: 303
location: presigned url that will retrieve a copy of the file directly from cloud storage
```