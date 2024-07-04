# Structure of folders
Please note that the folders are structured based on subjects. Inside each subject folder there will be all their data according to the data type.

**Template:**

* sub-[4-digit Subject number]
  * ses-[2-digit session number]
    * eeg
      * sub-1001_ses-01_task-SpAtt_run-[2-digit run number]_eeg.eeg
      * sub-1001_ses-01_task-SpAtt_run-[2-digit run number]_eeg.vhdr
      * sub-1001_ses-01_task-SpAtt_run-[2-digit run number]_eeg.vmrk
    * beh
      * sub-1001_ses-01_task-SpAtt_run-[2-digit run number]_logfile.mat
    * lfp
      * sub-1001_ses-01_task-SpAtt_run-[2-digit run number]_left.edf
      * sub-1001_ses-01_task-SpAtt_run-[2-digit run number]_right.edf
    * notes
      * sub-1001_ses-01_task-SpAtt_run-[2-digit run number]_notes.txt
    * anat
      * sub-1001_ses-01_FLAIR_run-[2-digit run number].json
      * sub-1001_ses-01_FLAIR_run-[2-digit run number].nii.gz
      * sub-1001_ses-01_T1W_run-[2-digit run number].nii.gz
      * sub-1001_ses-01_T1W_run-[2-digit run number].json

* Derivatives
  * sub
    * ses	

**Description**
* subject ID: 
  * 4-digit Subject number
    * this is the participant code with two extra digis [10] in the beginning of the code. 
    * for example: sub-01 -> sub-1001

* session ID:
  * 2-digit session code:
    * session number for each participant. It is usually 01 for all participants, unless a participant is coming for another session.

* task:
  * task is spatial attention for which we use SpAtt.

* run ID:
  * 2-digit number:
    * run number for each session. This is usually 01 unless you have to restart recording in a session. 

The remaining parts of the file name will be automatically added when using BIDS format
