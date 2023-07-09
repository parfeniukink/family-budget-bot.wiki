Here the example with <u>[🔗 DigitalOcean](https://www.digitalocean.com)</u> is presented

## 1. Go and [sign in to your DigitalOcean account](https://cloud.digitalocean.com/login)

## 2. Create the Droplet

![droplet_create_2](https://github.com/parfeniukink/family_budget_bot/assets/45270625/490549ff-59ef-49b6-b650-8d3d79babe15)

![droplet_create_1](https://github.com/parfeniukink/family_budget_bot/assets/45270625/e58e2661-0630-452b-8ae7-d983b0c64c67)

## 3. Wait for Droplet to set up

![droplet_create_inprogress](https://github.com/parfeniukink/family_budget_bot/assets/45270625/c26cf991-93e4-477d-9461-d66d75600d16)

## 4. Take the IP of your brand-new droplet to access via the SSH

![droplet_ip](https://github.com/parfeniukink/family_budget_bot/assets/45270625/0231a9e7-5ee5-46b2-9c05-d2b526a75cdf)



## 5. Connect to the remote server
```bash
ssh root@104.248.31.231
```

![ssh_connection](https://github.com/parfeniukink/family_budget_bot/assets/45270625/e0964bf0-2e15-4c14-97ba-ab212e3eed9a)


## 5. Update your system

```bash
apt update -y && apt upgrade -y
```

## 6. Create the systemctl worker for you bot

```
# Clone the project
git clone ...
```


1. Create a Systemd Unit File:
	- Open a terminal and navigate to the directory where you want to store the service file (e.g., `/etc/systemd/system`).
	- Use a text editor (e.g., `nano`, `vim`) to create a new file with a `.service` extension. For example, `mytelegrambot.service`.
2. Configure the Unit File:
	- Open the unit file you created in the previous step using your preferred text editor.
	- Add the following content to the file, modifying it to match your Telegram bot's configuration:

```other
[Unit]
Description=My Telegram Bot
After=network.target

[Service]
ExecStart=/usr/bin/python3 /path/to/your/bot_script.py
WorkingDirectory=/path/to/your/bot_directory
Restart=always
User=your_username

[Install]
WantedBy=multi-user.target
```

- Replace `/usr/bin/python3` with the correct path to the Python interpreter if it's different on your server.
- Replace `/path/to/your/bot_script.py` with the actual path to your Telegram bot script.
- Replace `/path/to/your/bot_directory` with the directory where your bot script is located.
- Replace `your_username` with your username or the username you want to run the bot as.
3. Save the Unit File.
4. Enable and Start the Service:
	- In the terminal, run the following command to enable the service:

    ```other
    sudo systemctl enable mytelegrambot.service
    ```

	- Then, start the service using the following command:

    ```other
    sudo systemctl start mytelegrambot.service
    ```

	- Verify that the service has started correctly and check its status with the following command:

    ```other
    sudo systemctl status mytelegrambot.service
    ```

	- If there are any issues, the output of the above command should provide information to help troubleshoot.
5. Manage the Service:
	- Once the service is enabled, you can use the following commands to manage it:
		- Start the service: `sudo systemctl start mytelegrambot.service`
		- Stop the service: `sudo systemctl stop mytelegrambot.service`
		- Restart the service: `sudo systemctl restart mytelegrambot.service`
		- Disable the service (stop it from starting automatically on boot): `sudo systemctl disable mytelegrambot.service`

That's it! Your Telegram bot should now be running as a `systemctl` service on your server, allowing it to start automatically on boot and providing you with convenient control over its lifecycle.
