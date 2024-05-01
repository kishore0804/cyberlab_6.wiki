Welcome to the cyberlab_6 wiki!

# Take metasploitable2 Linux and exploit any 2 existing vulnerabilities

# We need to use two VMs for this lab: the Kali Linux and the Metasploitable2-Linux.

### Setting up the Environment for Metasploit on Kali Linux:

Before we use the Metasploit framework, we need to setup the environment such as starting the database for it in Kali Linux.

Metasploit Framework uses PostgreSQL as its database,

$ service postgresql start

We can verify that PostgreSQL is running by executing the following command:

$ service postgresql status

Then we need to create and initialize the msf database by executing the following command:

$ msfdb init

![image](https://github.com/kishore0804/cyberlab_6/assets/109405629/ba701ab9-36fc-485f-8a8b-9a82a419edab)

### Starting Metasploit Framework:


$ msfconsole

![image](https://github.com/kishore0804/cyberlab_6/assets/109405629/5c87d8de-32bc-4e35-ba05-f47bc5481e06)


### Identifying the Attacking Target:

![image](https://github.com/kishore0804/cyberlab_6/assets/109405629/20525579-b0ad-4448-bdac-9326d7143da8)

### Launching Attacks Using Metasploit Framework: Using Vsftpd v2.3.4 Backdoor to Attack
To uncover the vulnerabilities in the metasploit kali or on another os we use nmap.

![image](https://github.com/kishore0804/cyberlab_6/assets/109405629/642c5f9f-4418-4936-9162-5eeda1e98707)

![image](https://github.com/kishore0804/cyberlab_6/assets/109405629/f98c7d51-44b6-44c1-9254-b2cc91f2b0c2)


![image](https://github.com/kishore0804/cyberlab_6/assets/109405629/2b060ec1-9771-40f9-abc1-d8cc4ea91ff2)


![image](https://github.com/kishore0804/cyberlab_6/assets/109405629/29de2b4d-5bb9-42a1-bcaf-5c1ddb0062c9)

### Vulnerability 2:

![image](https://github.com/kishore0804/cyberlab_6/assets/109405629/6ff9c3c8-d71b-4236-a732-1dd7a6961f8d)


![image](https://github.com/kishore0804/cyberlab_6/assets/109405629/21e36128-053b-42b1-a2e4-12ac78e12780)


![image](https://github.com/kishore0804/cyberlab_6/assets/109405629/686a8df8-7fd7-4579-906a-eb09288c6798)


![image](https://github.com/kishore0804/cyberlab_6/assets/109405629/8ebd7dcb-c724-4d6e-b75c-eb4212ad1477)



































