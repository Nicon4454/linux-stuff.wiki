# Run a Minecraft server on Startup.
Install Webmin

Once Webmin is installed then add a new chron job.
<img width="1904" alt="new chron job" src="https://github.com/Nicon4454/linux-stuff/assets/3824774/0511c1dd-908d-4c07-9079-41cfb43ccfbf">

that will open this next page 
<img width="1875" alt="Chron job Creation" src="https://github.com/Nicon4454/linux-stuff/assets/3824774/8ba409d1-da34-48f9-add1-5fe7ed263fcb">
you will need to fill in the info in the highlighted areas 

User will be the minecraft user you want to use.
make sure you change the when to run as when system boots.
then for the command you will enter this
`screen -dmS DW20 && screen -S DW20 -X stuff "cd /home/mcu/DW20-Create"$(printf '\r') && screen -S DW20 -X stuff "./start.sh"$(printf '\r')`