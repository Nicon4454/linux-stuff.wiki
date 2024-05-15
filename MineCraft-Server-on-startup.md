# Running a Minecraft Server on Startup

## [Install Webmin](https://github.com/Nicon4454/linux-stuff/wiki/Installing-Webmin-on-Ubuntu)

First, ensure you have Webmin installed on your system. If not, follow the installation instructions for your specific distribution.

## Adding a New Cron Job in Webmin

1. Open Webmin and navigate to the Cron Jobs module.

2. Click on "Create a new scheduled cron job" to add a new cron job.

   ![Create a new cron job](https://github.com/Nicon4454/linux-stuff/assets/3824774/0511c1dd-908d-4c07-9079-41cfb43ccfbf)

3. Fill in the required information in the highlighted areas:

   - **User:** Enter the Minecraft user you want to use.
   - **When to Run:** Select "When system boots" to run the job at startup.
   - **Command:** Enter the following command:

     ```bash
     screen -dmS DW20 && screen -S DW20 -X stuff "cd /home/mcu/DW20-Create"$(printf '\r') && screen -S DW20 -X stuff "./start.sh"$(printf '\r')
     ```

   This command starts a detached screen session named `DW20`, changes to the `/home/mcu/DW20-Create` directory within the screen session, and executes `./start.sh` to start your Minecraft server.

   ![Cron Job Creation](https://github.com/Nicon4454/linux-stuff/assets/3824774/8ba409d1-da34-48f9-add1-5fe7ed263fcb)

4. Save the cron job configuration.

Now, your Minecraft server will automatically start when the system boots, thanks to the cron job configured through Webmin.
