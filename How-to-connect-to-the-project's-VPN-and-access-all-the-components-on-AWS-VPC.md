1) Log in to [https://54.152.98.90](https://54.152.98.90) using the credentials shared via the Discord server.
2) Follow the instructions to download the client and the configuration file for your operating system. Connect to the VPN.
3) Append the following lines to your _hosts_ file. Linux and macOS users can find it at `/etc/hosts` and Windows users can find it at `C:/Windows/System32/etc/drivers/hosts`

`172.31.29.122 project497S.database_main`

`172.31.94.114 project497S.database_worker_1`

4) Go to your favorite DB Client and try connecting to the database at either of the 2 aforementioned hosts. We have 2 replicas of the database running on 2 different nodes. Username, Password, and Database name are there in the .env file shared over the Discord server a few days ago.