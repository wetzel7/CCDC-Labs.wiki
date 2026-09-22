<img width="812" height="390" alt="{E6451B54-C17D-4F6E-BD11-78D94DB24133}" src="https://github.com/user-attachments/assets/4869af12-eab9-400b-9529-ea40c2c2eef9" />

Found a crontab job under sudo user restarting the system using shuf script and systemctl reboot. Deleting the shuf script from /usr/bin/ disabled both scripts, however below it I did find the second job

<img width="435" height="569" alt="{985458C3-7BDC-41B5-87FB-78840B719CF5}" src="https://github.com/user-attachments/assets/a00e7c64-117c-403a-b78a-43741adf0724" />

Found multiple users and removed unsecured users including wilbert, goober, gamer2, apt and removed

Using Journalctl, I found a cronjob executing under user nobody, and using sudo crontab -u nobody -e, i was able to disable it

<img width="1223" height="166" alt="{EA0C4E69-BE66-42A4-8409-27ABE242A6A5}" src="https://github.com/user-attachments/assets/c5fa4afc-b613-452d-a859-bacea0f837b3" />

<img width="938" height="50" alt="{56C9B203-7DE9-438E-99BD-E45F168E4F7F}" src="https://github.com/user-attachments/assets/fb9075f2-968b-4ff7-b625-69ec265d3a93" />

I found another version of the first cron in /etc/cron.d/roulette, and deleted it


Upon testing on Ben's freshly deployed VM, using sudo rm /usr/bin/shuf disables all cron rebooting scripts on the system

Using HTOP and the tree view, I was able to find a persistence signal coning from /usr/bin/xrdl

<img width="884" height="38" alt="{A024CDF1-301E-4784-87E2-565E77F38BB9}" src="https://github.com/user-attachments/assets/57607711-2b1b-4f76-8048-12b5cc4e75bc" />

<img width="687" height="165" alt="{BCADC835-6CDB-48E3-BB94-4AC22E272EFB}" src="https://github.com/user-attachments/assets/7269e21e-6e31-4a23-90b5-2c12bcb7d0a3" />

<img width="1336" height="544" alt="{FF9FDD97-7FBD-4F84-A7D7-2BCB2AE79A43}" src="https://github.com/user-attachments/assets/e60b43e7-310b-43c8-91f3-7317044b234e" />

I was able to remove the persistence malware by killing service and removing the file
