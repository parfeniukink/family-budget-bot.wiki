🤔 If you have cloud storage that synchronizes with your local folder would be great to set up copying from the external server right into your cloud folder.

For that, you can create an independent cronjob on a server that creates database dumps and another cronjob that works on your local machine that copies it from the server.

For example, let's add a new job for copying dump from the server every 5 hours on MacOS to the iCloud folder

```bash
*   */5   *   *   *   scp <username>@<server>:/root/family_budget_bot/db.sqlite3 $HOME/Library/Mobile\ Documents/com~apple~CloudDocs/family_budget_dump.sqlite3
```
