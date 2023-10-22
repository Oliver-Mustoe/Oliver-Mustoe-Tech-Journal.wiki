This page journals content related to Federated Identity Lab.

**Table of contents:**

-   [Creating a Github app](#creating-a-github-app)

-   [Setting up Flask app](#setting-up-flask-app)

-   [Setting up Github and Flask app on AWS](#setting-up-github-and-flask-app-on-aws)

-   [Reflection](#reflection)

# Creating a Github app

First I went to my "Settings" \> "Developer settings":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image1.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image2.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image11.png)

Then I went to "OAuth Apps" section \> "Register a new application":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image16.png)

This gave a registration page I filled it in with the following information:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image17.png)

Registered:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image12.png)

Then I pressed "Generate a new client secret":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image13.png)

This generate a client secret which I copied onto my xubuntuwan box:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image29.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image20.png)

# Setting up Flask app

After generating my Github app, on xubuntuwan I installed python3 venv with the following:

```bash      
sudo apt update -y
sudo apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev -y
sudo apt install python3.10-venv -y
pip3 install virtualenvwrapper
```

I would then created the following "oauthlab" folder and then a "cred.json" file:

```bash         
mkdir ~/oauthlab
vi ~/oauthlab/cred.json
```

Filled in cred.json with the following (look above for client id, previously saved client secret to the xubuntuwan box so I copied it here):

```json         
{
    "client_id":"{INSERT_CLIENT_ID}",
    "client_secret":"{INSERT_CLIENT_SECRET}",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image14.png)

Then I edited a file located in `~/oauthlab/webapp.py` with `vi` to run the web app - code for this is found [here](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-440/oauthlab/webapp.py).

Then I installed and sourced a Python virtual environment:

```bash         
python3 -m venv ~/oauthlab/venv
source ~/oauthlab/venv/bin/activate
```

As well I installed the needed requirements:

```bash         
pip3 install wheel
pip3 install Flask
pip3 install pyOpenSSL
pip3 install requests_oauthlib
```

Then I ran the Python webapp:

```bash         
python3 ~/oauthlab/webapp.py
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image19.png)

When I headed to "<https://127.0.0.1:5000>" I was prompted to login:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image6.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image25.png)

Once authorizing I was able to see my profile (more information included but is cut from the screenshot):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image23.png)

# Setting up Github and Flask app on AWS

I would create a new Ubuntu 22.04 LTS instance, using my [AWS guide](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/AWS-reference) as a reference to create the new key pair, instance, and security portgroup.

Created key pair:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image15.png)

Created security group (did not touch outbound rules):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image10.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image8.png)

Created Ubuntu instance:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image3.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image21.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image9.png)

(**NOTE:** "Configure storage" and "Advanced details" sections were left DEFAULT!)

Created instance:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image18.png)

I would also create another Github app like the one made in [Creating a Github app](#creating-a-github-app) with the following settings (used "New OAuth App"):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image24.png)

(**NOTE FOR BELOW:** URL is the public IPv4 DNS for my AWS instance at port 5000 INSTEAD "127.0.0.1" at port 5000 USED ABOVE. Callback below is also cut off, should be "<https://ec2-3-93-167-162.compute-1.amazonaws.com:5000/callback>")

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image27.png)

Also generated a client secret for the new app;

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image28.png)

Back on xubuntuwan I would ssh into my new AWS instance after transferring over my created keypair:

```bash         
chmod 400 Oauth-Prod-SEC-440-OM.pem
ssh -i Oauth-Prod-SEC-440-OM.pem ubuntu@ec2-3-93-167-162.compute-1.amazonaws.com
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image5.png)

I would then update my webapp to be able to get the script location from any directory and have the Flask application run on all IPs. I would call this file [webapp2.py](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-440/oauthlab/webapp2.py).

On the AWS instance, I created a directory structure and used wget to my webapp2.py file and install the needed pre-reqs:

```bash         
mkdir ~/oauthlab
cat > ~/oauthlab/cred.json << EOF
{
    "client_id":"{INSERT_CLIENT_ID}",
    "client_secret":"{INSERT_CLIENT_SECRET}",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}
EOF
wget https://raw.githubusercontent.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/main/SEC-440/oauthlab/webapp2.py -O ~/oauthlab/webapp2.py
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image26.png)

I would then fill in the cred.json file with the Oauth-Prod-SEC-440-OM client id and secret information!

Then I would setup my python virtual environment:

```bash         
sudo apt update -y
sudo apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev -y
sudo apt install python3.10-venv -y
pip3 install virtualenvwrapper
python3 -m venv ~/oauthlab/venv
source ~/oauthlab/venv/bin/activate
pip3 install wheel Flask pyOpenSSL requests_oauthlib
```

And finally ran my webapp2:

```bash         
python3 ~/oauthlab/webapp2.py
```

When I went to "<https://ec2-3-93-167-162.compute-1.amazonaws.com:5000>" I was met with the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image7.png)

After authorizing the app works! (full URL includes a "/profile"!):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image22.png)

(**NOTE:** I restarted the instance once and it turns out that changes the IP! As I needed to get another screenshots I turned on the instance \> got the new instance Public DNS \> changed in my Github application the URL address. Below shows that the application does work after a restart:)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/federated/media/image4.png)

# Reflection
Federated identities with OAuth is a very interesting concept as it allows one account to be used for multiple programs. It's setup was also surprisingly easy for Github integration, as I had not problems with the setup. For the future I think it would be very interesting to see how the setup might work for something like Google gmail account OAuth or for Microsoft OAuth.