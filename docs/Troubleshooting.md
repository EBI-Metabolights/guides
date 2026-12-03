# Troubleshooting

Use this page to diagnose common account, validation, metadata, and file-transfer problems. For step-by-step instructions, see the [submission guide](Submission_Guide.md), [quick start guide](index.md), [files guide](Files.md), and [Globus guide](Globus.md). The existing [FAQs](FAQs.md) cover additional questions.

When asking for help, include your temporary request ID (`REQ...`) or study accession (`MTBLS...`), the step you were performing, the exact error message, and when it happened. Do not send your password or a private reviewer access token.

## Account and study access

### Issue: I cannot sign in or access my account

**Possible solution**

- Use the email address associated with your MetaboLights account.
- Follow the [existing-user login](MetaboLights_account.md#existing-user-login) or [new-user registration](MetaboLights_account.md#new-user-registration) instructions, as appropriate.
- If you still cannot sign in, contact [MetaboLights Help](mailto:metabolights-help@ebi.ac.uk). Do not include your password in the message.

### Issue: My study is missing, or a collaborator cannot edit it

**Possible solution**

- Check that you are signed in with the account associated with the study. In **My Studies**, check the status filter as well as the full study list.
- Authors do not automatically receive access to a private study. The submitter can add the collaborator as an author using the collaborator's MetaboLights account email, select the author, and choose **Make Submitter** to grant edit access.
- If the account is correct and the person has been granted access but still sees an **Insufficient permissions** error, contact MetaboLights Help with the study ID and the affected account email.

### Issue: I cannot edit a private study

**Possible solution**

- Change the study status to **Provisional** before making amendments.
- After editing, rerun validation, resolve errors, and set the status back to **Private**.
- See [updating a private study](index.md#overview) and the [study submission guide](Submission_Guide.md).

## Validation and metadata

### Issue: I cannot move a provisional study to Private

**Possible solution**

- Open the **Validations** tab and run validation. Resolve every reported **Error**; warnings do not block the status change according to the current guide.
- Check that the study has the required contact information, including a Principal Investigator.
- After correcting metadata or files, run validation again. A previous report may not include the latest changes.
- See the [validation steps in the quick start guide](index.md#overview).

### Issue: My study shows a temporary lock while I change its status

A status change or another background task can temporarily make a study view-only. The notice may say that a curator or background task is using the study.

![Example of the temporary study lock screen](assets/images/NEW_GUIDES/LOCKED.png)

- Wait for the operation to finish, then refresh the study and try again.
- If the lock remains, or appears when no operation is in progress, contact [MetaboLights Help](mailto:metabolights-help@ebi.ac.uk) with the study ID, a screenshot, and the time and action that triggered it.

### Issue: The validation report still shows an error after I fixed it

**Possible solution**

- Rerun validation after changing metadata or uploading files.
- Wait for the job to finish, then check the newest report in the report selector or download it for details.
- Confirm the change was saved or synchronized before starting validation again. See [metadata updates](Files.md#metadata-files).

### Issue: Sample or assay validation reports missing or unmatched samples

**Possible solution**

- Make sure each sample name is unique and is referenced in the relevant assay table.
- Check that the required sample and assay fields are complete and that ontology terms are selected where required.
- Preserve the metadata template's original columns, column order, and headers when editing it outside the online editor.
- See the [sample guide](Samples.md) and [assay guide](Assay.md).

### Issue: A factor or sample validation rule fails

**Possible solution**

- Check that factor values are filled in for the relevant samples and that the values describe the groups in the study.
- Each factor must have at least two values. Empty factor cells generate a warning; fill in values where they apply and review any remaining warning.
- When removing a factor from a downloaded sample sheet, remove the factor in the online editor as well. Remove all associated factor columns, including any unit and ontology columns.
- See [adding and removing sample factors](Samples.md#factors).

### Issue: Protocol validation fails

**Possible solution**

- Check that each protocol name is at least 8 characters and its description is at least 40 characters.
- Complete the protocol sections expected for the selected assay, such as sample collection, extraction, chromatography, mass spectrometry, data transformation, or metabolite identification.
- See the [protocol guide](Protocol.md).

### Issue: The MAF is missing, unreadable, or fails validation

**Possible solution**

- Make sure the MAF is not empty and is referenced in the assay's **Metabolite Assignment File** column.
- Check that `database_identifier` is the first column, required columns remain in their expected order, sample names match the study, and there are no empty rows.
- Do not change the template's column names or order. Add any permitted extra columns only where the [MAF guide](MAF.md) describes.

## Files and transfers

### Issue: Uploaded files do not appear in the study

**Possible solution**

- Wait for the transfer to finish. A completed upload to the private transfer folder is not yet visible in the study.
- On the **Files** tab, select **Index Data Files** for raw and derived data. Metadata files use the separate **Synchronise Metadata & Results Files** action.
- Allow the indexing or synchronization job to finish, then refresh the editor.
- See [upload and indexing](Files.md#upload-indexing).

### Issue: The assay says raw or derived files are missing

**Possible solution**

- Confirm that the files have been uploaded and indexed.
- Check that the filename in the assay table matches the uploaded filename exactly and is in the correct **Raw Spectral Data File** or **Derived Spectral Data File** column.
- Include the `FILES/` prefix and the full subfolder path when files are stored in subfolders. For example: `FILES/RAW_FILES/subfolder/sample.raw`.
- For `.wiff` data, upload and reference both the `.wiff` and `.wiff.scan` files.  
- See [file organization and assay paths](Files.md#raw-data) and the [assay guide](Assay.md).

### Issue: A filename or folder name is rejected

**Possible solution**

- Use only letters, numbers, hyphens, underscores, and dots in data filenames and subfolder names. Remove spaces and other special characters, then update any assay paths to match the new names.
- Check that the file format is supported in the [accepted raw data formats](Files.md#accepted-file-formats-for-raw-data).

### Issue: A raw data folder fails validation or cannot be uploaded as a folder

**Possible solution**

- Compress each raw data folder (such as `.d`, `.raw`, or an NMR raw data folder) into its own archive. Do not put multiple raw data folders into one ZIP archive.
- Upload the archive and reference its full path in the assay table.
- See [zipping raw data folders](Files.md#zipping-raw-data-files-folders).

### Issue: My metadata edits do not appear, or the metadata upload is rejected

**Possible solution**

- Keep the original filename and, when using FTP or Aspera, keep the original file format. Do not change the template's column headers or order.
- The drag-and-drop metadata feature accepts `.txt`, `.tsv`, `.csv`, `.xls`, and `.ods` files. Alternative formats are supported through drag and drop; FTP and Aspera uploads must use the original metadata filenames and formats.
- The `i_Investigation.txt` file links the study's metadata components. Preserve its structure; if the editor stops recognizing sections after this file is changed or duplicated, contact support with the study ID.
- After an FTP or Aspera upload, select **Synchronise Metadata & Results Files**. With drag and drop, select **Update All**. Wait for the operation to finish and refresh the editor.
- See [metadata file upload and synchronization](Files.md#metadata-files).

### Issue: I cannot find or browse to my private FTP folder

**Possible solution**

- Find the FTP server, username, password, and remote folder in the study-creation email or in **Files → Upload → Private FTP Upload**.
- In your FTP client, enter the assigned remote folder path in the **Remote site** field. The folder may not be browseable from the server's root until you enter that exact path.
- Keep the password private. If the assigned details do not work, contact [MetaboLights Help](mailto:metabolights-help@ebi.ac.uk) with the study ID; do not include the password.

### Issue: An Aspera transfer is stuck, incomplete, or leaves `.aspx` files

**Possible solution**

- Open Aspera Connect and check whether the transfer is paused or still running. Resume it and wait for completion before indexing the files.
- Run the [Aspera test connection](https://test-connect.asperasoft.com/) check. If a firewall or proxy blocks the connection, ask your local IT team to review the Aspera connection requirements described in the [FAQ](FAQs.md#upload-download).
- If you cannot use Aspera, try FTP or Globus. If `.aspx` files remain after confirming the transfer is complete, contact [MetaboLights Help](mailto:metabolights-help@ebi.ac.uk) before removing them.

### Issue: Globus upload is unavailable or reports a permission error

**Possible solution**

- Add your exact Globus identity to your MetaboLights account profile and save it.
- In the study's **Files** section, use **Link** to grant the study endpoint access before transferring files.
- To transfer directly from a personal computer, install and configure Globus Connect Personal.
- After the transfer finishes, use **Unlink** to remove the permission. If access still fails, contact [MetaboLights Help](mailto:metabolights-help@ebi.ac.uk) with the study ID and the step that failed.
- See the [Globus integration guide](Globus.md).

### Issue: I need a file moved or a deleted file restored

**Possible solution**

- Contact [MetaboLights Help](mailto:metabolights-help@ebi.ac.uk) with the study ID and the filenames or folders involved. The FAQ directs users to support for file moves and deleted-file recovery.
- Avoid deleting or re-uploading files until support has confirmed the safest way to proceed.

## Reviewer access and public release

### Issue: A reviewer cannot open my private study

**Possible solution**

- Confirm the study is **Private** and share the reviewer link. If prompted, share the private access token with the intended reviewer through a secure channel.
- Treat both the link and the token as confidential. Anyone with the link and token may be able to view the private study before publication.
- If the reviewer still cannot access the study, contact [MetaboLights Help](mailto:metabolights-help@ebi.ac.uk) with the study ID. Do not include the token in the support request.

### Issue: A study is not public after I selected a release or publication date

**Possible solution**

- Check the study status and release date in the editor. MetaboLights may release a study when its release date is reached or after notification of the corresponding publication.
- The guide says public availability can take up to 24 hours. Manual curation may extend the release timeline.
- If the study remains unavailable after that period, contact MetaboLights Help with the accession and release details.

## Contact MetaboLights Help

Email [MetaboLights Help](mailto:metabolights-help@ebi.ac.uk) if the steps above do not resolve the issue, or if it involves account permissions, moving files, or recovering deleted files. Include the `REQ...` or `MTBLS...` identifier, the exact error text, what you tried, and the approximate date and time. Remove passwords and private access tokens from screenshots and messages.
