Merritt File download requests are handled by creating a [presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html) to the file in cloud storage.  This feature is implemented across each of the cloud storage providers utilized by Merritt.

File retrieval links in the Merritt User Interface make use of this retrieval mechanism.

Presigned URL's have an expiration time.  Once the expiration time has passed, a new presigned URL will need to be generated for access.

## File $etrieval request
```
GET https://merritt.cdlib.org/api/presign-file/{ObjectArk}/{ObjectVersion}/{FilePath}
```
- __{ObjectArk}__ - Url-encoded representation of the Object Ark containing the file to be retrieved
- __{ObjectVersion}__ - Version number containing the file to be retrieved
- __{FilePath}__ - Url-encoded representation of the path to the file within the object

### Optional Parameters
- __no_redirect__
  - if "true", the presigned url will be sent in a json payload rather than in a redirect header
- __contentDisposition=attachement (optional)__
  - This flag controls whether to display the retrieved file in the browser or download the file as an attachment.


## File retrieval response

### Response Status
```
Response Status: 303
```

### Response Headers
The value of the __location__ response header can be used to redirect the user to the presigned url to access the file.
```
location: presigned url that will retrieve a copy of the file directly from cloud storage
```