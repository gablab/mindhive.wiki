Have you noticed that space on your partition is running a bit low?  Are you encountering errors like "<b>No space left on device.</b>"?

When you run out of storage space, you can't write ANY new data to the cluster, which means data analysis stops cold, and people with home directories in the maxed-out partitions might not even be able to log-on to the cluster.

Even though more storage space can be purchased, this is not a panacea because we will fill it again as we collect and store new data.  The best way to stave off these space-crunches is to be good citizens about how we store data on mindhive.  Following, I will summarize a few ways you can reduce your storage footprint, and also show you some linux tools for figuring out how much space you're using and where.

## Tips for reducing your storage footprint:
### 1) Zip your dicom files after they've been converted for analysis. 
You reduce the space your dicoms take up by as much as 70% if you zip them.  A typical subject can take up to 2GB in dicom files.  For a 20 subject study, you can reduce your storage footprint from 40G to just 12G by zipping your dicoms.

### 2) Delete your intermediate and pre-processing files.
In the pipeline, you can delete everything in your "working/" directory, because the stuff you want to keep should have been saved to your "datasink/" directory.  The most space-consuming parts of fMRI data analysis are preprocessing, where you essentially create 3 or 4 copies of your data (realigned, coregistered, smoothed, normalized, etc).  For example, by deleting the unnecessary intermediate files from the ANTS normalization process for just one project, we just freed up over 420GB (yes, that's a lot).

### 3) Delete any old or duplicate analysis.
Did you try smoothing at 4, 6, and 8mm to see if it improved your SNR?  Did you run several models looking at with/without motion regressors or art outliers?  Are you keeping all the old analyses you decided you don't need anymore? Once you're finished playing with different analysis options, delete the ones you're not using anymore.

### 4) Projects leaders should keep track of where their data are being stored
Are there unnecessary or duplicate copies of data in TAs home folders?  Some TAs have left the lab, but their user folders are still full of files.  Data on shared projects should be kept in a place accessible to all the members of that group so data management can continue after people leave.

## Helpful linux tools for managing space:
### 1) How much space is available?
If you ever want to see how much space is available on the gablab partition, here is the command (from the terminal):
`df -h /mindhive/gablab`
If we run it now, we get this output:
<blockquote><pre>Filesystem            Size  Used Avail Use% Mounted on
munin:/vol/vol1        12T   12T   53G 100% /mindhive/gablab</pre></blockquote>
So we know gablab has 12 terabytes available, and has used all of that except for 53G.
(For reference, to store the fMRI analysis of 10 minutes of data from 30 subjects takes approximately 50GB, so only one study could run only one analysis with the space available presently).

### 2) How much space is my analysis using?
If you want to what parts of your analysis are taking up the most space, you can use the command `du`
For example, going to my Nonwords project (/mindhive/gablab/lex/NDR/), and typing this command, we can see how much space is being used, and by what folders:
    `du -hsc *`
<blockquote><pre>17G    ants
4.1G   freesurfer
28G    pipeline
6.8G   dicoms
56G    total</pre></blockquote>
As an exercise, it looks like my pipeline/ directory is taking up most of that space.  If we use `du -hsc` to look inside the pipeline directory, we find I actually have a "working/" directory full of intermediate files that I don't need.  I deleted this directory and freed up 15G!

By being conscientious of the data we're writing & storing, and by doing periodic accounting of the space each of us is using with the command `du`, we can help to reduce our individual storage footprints and reduce the number of these "space crunches" that are so bad for our science.

If you have questions, or I can help you in accounting for the space you're using, please let me know.

Best,
--Tyler
