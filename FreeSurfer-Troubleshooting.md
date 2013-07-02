[[FreeSurfer Overview]]

**Reconstruction Troubleshooting**

If you notice that your job disappears from the iqstat queue after a few seconds (you may also see that the **S** column says **E** or that your job color is green), there's been an error. Usually, this means that the queue believes that your job is still processing. In this case, you need to remove the file that makes the queue think this and reload the job onto the queue by doing the following:
```bash
$ rm /path/to/subjects/directory/subjectfoldername/scripts/IsRunning.lh+rh
```
*This removes the file.*

Now try reloading it on the queue with  
```bash
$ echo "recon-all -autorecon2-cp -autorecon3 -subjid <Subject Folder Name>" | qsub -V -N <Subject Folder Name> -o ./logs/ -e ./logs/ -q recon
```
for control point recon, or for white matter recon:
```bash
$ echo "recon-all -autorecon2-wm -autorecon3 -subjid <Subject Folder Name>" | qsub -V -N <Subject Folder Name> -o ./logs/ -e ./logs/ -q recon
```
[[FreeSurfer Overview]]