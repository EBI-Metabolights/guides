# FAQs
## Upload Download
### *What is the difference between FTP and Aspera?*
FTP, or File Transfer Protocol, is a standard network protocol for exchanging files across the internet. Aspera is a faster alternative to FTP and provides greater user control enabling individual transfer rates and bandwidth sharing to be set.


If Aspera Connect cannot connect, a firewall or proxy may be blocking the transfer. Run the [Aspera test-connect](https://test-connect.asperasoft.com/) check and ask your local IT team to review outbound connections to `hx-fasp-1.ebi.ac.uk` or `fasp.ebi.ac.uk` on port `33001`. If the problem persists, contact [MetaboLights Help](mailto:metabolights-help@ebi.ac.uk) with your study ID and Aspera log files. [Find Aspera log files](https://www.ibm.com/support/pages/where-are-logs-ibm-aspera-connect-located). For other transfer options, see the [Files guide](Files.md#upload-indexing) or the [Globus guide](Globus.md).

### *How to use FTP uploader (e.g. FileZilla)*

Use the FTP server, username, password, and remote folder path from the study-creation email or from **Files → Upload → Private FTP Upload**. In FileZilla, connect to the server, then paste the exact remote folder path into **Remote site**; the folder may not be browsable from the server root. See the [FTP instructions](Files.md#2-ftp-recommended-for-large-set-of-files).

![Portal](assets/images/FileZilla.jpg)

### *Can I upload a ZIP archive?*

MetaboLights accepts raw and derived data files, plus compressed versions of raw or derived data folders such as `.d`, `.raw`, or NMR raw-data folders. Compress each folder separately; a single ZIP archive containing multiple raw-data folders is not accepted. See [zipping raw-data folders](Files.md#zipping-raw-data-files-folders).



## Files
### *Error: Insufficient permissions*
If this appears when opening or editing a study, check that you are signed in with the account associated with the study. Authors do not automatically have edit access; the submitter can grant it by choosing **Make Submitter** for the collaborator. See [study access for authors](Submission_Guide.md#study-access-for-authors) and [account and access troubleshooting](Troubleshooting.md#account-and-study-access). For a Globus permission error, see the [Globus troubleshooting steps](Troubleshooting.md#files-and-transfers).

### *Error: No raw or derived files found in the assay*
Confirm that the data files have been uploaded and indexed. Reference each file in the appropriate assay column using its exact path, including the `FILES/` prefix and any subfolders. 

Example:

FILES/DERIVED_FILES/subfolder/file.mzml

FILES/RAW_FILES/subfolder/folder.d.zip

MS assays require a raw or derived file reference; when raw instrument files are unavailable, use an accepted open-source format. NMR assays also require acquisition-parameter and free-induction-decay file references. See [upload and indexing](Files.md#upload-indexing) and the [assay guide](Assay.md).



### *Can I edit or upload metadata files in Excel?*

You can edit downloaded metadata files in Excel, but keep the existing column names and order. The drag-and-drop uploader accepts `.txt`, `.tsv`, `.csv`, `.xls`, and `.ods` metadata files. Uploading alternative formats is supported only through drag and drop; FTP and Aspera require the original metadata filenames and formats, including TSV for MAF files. See [supported metadata formats](Files.md#supported-metadata-file-formats) and the [MAF guide](MAF.md).

### *Can I submit a spreadsheet of results without raw or derived data files?*

No. A study requires raw spectral data or, when instrument files are unavailable, an accepted open-source derived format. A spreadsheet of measurements does not replace these data files. See [accepted raw and derived formats](Files.md#accepted-file-formats-for-raw-data).

### *How can I move files from one folder to another?*
Use an FTP client such as FileZilla to access your private FTP folder. You can create, delete, or rename subfolders and organize or rename files. For connection instructions, see the [FTP guide](Files.md#2-ftp-recommended-for-large-set-of-files).
Contact [MetaboLights Help](mailto:metabolights-help@ebi.ac.uk) with the study ID and the current and intended file paths if you are experiencing issues. Avoid deleting and re-uploading files until support advises you how to proceed.

### *Can I upload custom folders to my study?*
Use `RAW_FILES` for raw data and `DERIVED_FILES` for converted data; you can create subfolders to organize them. File and folder names may contain letters, numbers, hyphens, underscores, and dots, but not spaces. Include the full path with the `FILES/` prefix in the assay table. See the [Files guide](Files.md#raw-data) and [assay guide](Assay.md).

### *How do I recover deleted files?*
Contact [MetaboLights Help](mailto:metabolights-help@ebi.ac.uk) promptly with the study ID and the deleted file or folder path to ask whether it can be restored. Avoid re-uploading a replacement until support advises you.

## Sample
### *What is the difference between sample name and source name?*
**Source Name** identifies the source material and can be the same as the Sample Name. **Sample Name** is the unique identifier for a sample; use it consistently in the Sample and Assay metadata and, where applicable, in the MAF. See the [Samples guide](Samples.md).

### *Should I include blanks and quality-control samples?*

If blanks or pooled quality-control samples were part of your experiment, please include them in the Sample sheet and identify their role in **Sample type** (for example, solvent blank or pooled quality control sample). Reference their data in the relevant Assay. See the [Samples guide](Samples.md).

### *Does every sample need a value for each Study Factor?*

A sample can have a blank factor value, but this produces a validation warning. Each factor column still needs at least two values. Fill in values where they apply and review any warning that remains. See [Study Factors](Samples.md#factors) and the [sample validation rules](https://github.com/EBI-Metabolights/mtbls-validation/blob/main/docs/validation-rules/sample-validation-rules.md).

## Assay
### *Error: All Raw and Derived Spectral Data Files are missing from assay*
Confirm that the data files have been uploaded and indexed. Reference each file in the appropriate assay column using its exact name and full path, including `FILES/`. MS assays require a raw or derived file reference; NMR assays require the acquisition-parameter and free-induction-decay files as well as derived files. See the [Assay guide](Assay.md) and [file indexing instructions](Files.md#upload-indexing).

### *What is the difference between "Raw Spectral Data File" and "Derived Spectral Data File"?*
**Raw Spectral Data File** refers to the unprocessed file produced by the analytical instrument. **Derived Spectral Data File** refers to an accepted converted format, such as mzML or nmrML. Reference the full path in the matching Assay column. See [accepted file formats](Files.md#accepted-file-formats-for-raw-data).

### *How should I describe replicates in my assay?*
The standard Assay template has no dedicated `replicate` column. Keep the template structure, describe the replicate design in **Protocols**, and use **Study Factors** for conditions or groups that distinguish samples. See the [Assay guide](Assay.md), [Samples guide](Samples.md#factors), and [Protocol guide](Protocol.md).

## MAF

### *How can I add the columns to include the peak area of each metabolite identified per sample?*
Enter per-sample values in the sample columns on the right of the MAF; these headings are added from the study's sample names. If they are missing, download the MAF and add a column for each sample using the exact Sample Name as its heading. 
Use `smallmolecule_abundance_sub` for aggregate values, not per-sample values. 
**Very Important**: Do not change the existing MAF structure; add any other permitted columns only after `smallmolecule_abundance_std_error_sub`. See the [MAF guide](MAF.md#lc-ms-and-gc-ms-maf).

### *Where do I describe units for values in the MAF?*
The current MAF template has no dedicated units column for abundance values. Use consistent values and describe their units and any normalization in the relevant Protocols. The `retention_time` field should contain a numeric value using the unit reported by your analysis pipeline. See the [MAF guide](MAF.md#lc-ms-and-gc-ms-maf).

### *How should I record retention times that vary between batches?*
The `retention_time` field expects a numeric value, so do not put several batch-specific values in one cell separated by slashes or a pipe. If retention times vary by batch, describe the method and variation in Protocols and contact [MetaboLights Help](mailto:metabolights-help@ebi.ac.uk) for advice on representing them in the MAF.

