Welcome to the aws-das wiki!


# Setup Development Environment

Make sure that you have web server is running. You can check the status using systemctl below
```
sudo systemctl status httpd
```
if it is not active, you can activate it systemctl start option 
```
sudo systemctl status httpd
```

Check if web application is runnin gon Localhost using Telnet
```
telnet localhost 80
```
If telnet is not install, run below command to install telnet.
```
sudo yum install telnet -y
```



once you are able to confirm that local webser server is running you can go to your ec2 and copy public DNS Name and run on the browser.
here the sample DNS screen shot as reference.

![image](https://user-images.githubusercontent.com/1590866/159248875-c2ae62b3-c1fa-407e-892e-2bd1b219899f.png)

# Creating Virtual Environment
```
mkdir das-lab
cd das-lab
python3 -m venv das-lab-env
```
check if the environment has been created and source the activate as executable file
```
ls -ltr das-lab-env/bin
source das-lab-env/bin/activate
```
you should be able to see additional name in the prefix of prompt with virtual environment name as shown below.

![image](https://user-images.githubusercontent.com/1590866/159254194-051f76ad-5f1e-45e1-b9ef-dc3efffa360f.png)

Now you can Install Jupyterlab using pip commaand on Virtual environment
```
pip install jupyterlab
```
once you success install jupyterlab, you can launch jupyterlab now
```
jupyter lab --ip 0.0.0.0
```
You can run Jupyter lab in the background by using nohup
```
nohup jupyter lab --ip 0.0.0.0 &
```
To see the log you can use tail command
```
tail nohub.out
```

once it started you can see the log of the URL you can access Jupyterlab through browser. You shall enable security Group for port 8888. Copy the token in the console to login into Jupyter lab.

# Increase EBS storage.

Default size of EBS is 10 GB. You can validate it using df command 
```
df -h
```

