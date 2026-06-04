If you have submitted an object to Merritt and need to update the object contents or the object metadata, you can submit new files to the existing object and/or update its metadata by specifying either the local identifier or the primary identifier for the object.

- Object metadata here refers to the four fields Merritt provides on the **Add Object** screen: title, creator, date and local identifier. Changes made here will influence search results in Merritt.
- If you originally provided a local identifier for the object, you will be able to edit it by specifying that local identifier on the **Add Object** screen.
- If you did not supply a local identifier, or if you are trying to add a new local identifier, first display the object in Merritt and make a note of its primary identifier (Merritt-assigned ARK). Then you will need to prepare a manifest or container to submit (steps provided below).
    - Upon submission of the manifest or container, Merritt will create a new object version as a result of any edits you make, including edits to object metadata.

### Add a _single_ file to an existing object: Steps
- If you are adding or updating only _one file_ in a single or multi-file object and know its **primary identifier**:
    - Note the primary identifier of the object.
    - Using the **Add Object** screen, enter the primary identifier in the Primary ID field. Then click the Browse button to select the file you wish to add.
    - Click the Submit button. Merritt will then add or update the single file you uploaded in the object that was specified via its primary identifier.
- If you are adding or updating only _one file_ in a single or multi-file object and know its **local identifier**:
    - Note the unique local identifier of the object.
    - Using the **Add Object** screen, enter the local identifier in the Local ID field. Then click the Browse button to select the file you wish to add.
    - Click the Submit button. Merritt will then add or update the single file you uploaded in the object that was specified via its local identifier.

### Update an existing object using either a manifest or a container file: Steps
1. If you need to add multiple files to an existing object, we recommend that you either create and upload an object manifest, or upload a container file that includes the new content to be added. With either method, the file and folder hierarchy in the existing object needs to be considered. i.e., the URL(s) in a manifest should reflect this hierarchy so new files are deposited into the desired object folder. The same is also true for the organization of files inside a container that is to be submitted. 
2. If using a container, go to the **Add Object** screen, select the container file using the Browse button, enter the existing object's primary identifier (Merritt-assigned ARK) into the Primary ID field, and click the Submit button. Otherwise skip to step 3.
3. If using a manifest, create an object manifest ([for reference, see mrt-ingest-manifest](https://raw.githubusercontent.com/CDLUC3/mrt-doc/refs/heads/main/sampleFiles/4blocks.checkm)).
4. On the **Add Object** screen, use the Browse button to select your manifest .checkm file. Specify any changes to title, creator or date metadata in the corresponding web form fields.
    a. If you did not originally supply a local identifier or are trying to add a local identifier, first display the object in Merritt and make a note of the primary identifier (Merritt-assigned ARK). Enter this ARK in the Primary ID field. Then enter the desired local identifier in the Local ID field.
    b. If you originally provided a local identifier, you will not need to provide a primary identifier. Instead, enter the correct local identifier in the Local ID field.
5. Click the Submit button.