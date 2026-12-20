# Website

Personal website to display some data products and to impose my will on the internet via blog. 

The framework is quite simple and a must-have skill for serious data scientists as standard 
visualization and DevOps tools are far too limited to meet the requirements for all open-ended DS work.
When operating at scale within an enterprise the AWS/Python/Vue.js tech stack here will have diminished
returns and high technical debt. But for a solitary DS (or small team) trying to present creative solutions
this is the best I have seen.

AWS EC2 -> SQL Database -> Python Backend with DS models -> Vue.JS Frontend


<img src="docs/logos/logo.jpg" alt="Website logo" width=256>

---
<p>
<img src="docs/logos/flask_logo.png" alt="Flask Logo" width=128/>
<img src="docs/logos/vue_logo.png" alt="vue Logo" width=128/>
<img src="docs/logos/docker_logo.png" alt="Docker Logo" width=128/>
<img src="docs/logos/nginx_logo.png" alt="NGINX Logo" width=128/>
<img src="docs/logos/aws_logo.png" alt="AWS Logo" width="128"/>
</p>

---

## Development

Run two independent apps that do not communicate with each other for debugging and dev

- `cd backend`
- `set FLASK_APP=run.py` (`export FLASK_APP=run.py`)
- `pip install -e .`
- `flask run`
- `cd frontend`
- `npm install`
- `npm run serve`

The full app can be run through docker.
- `cd website`
- `docker-compose up --build`

*HINT*: clear up disk space with `docker system prune -a --volumes`

### Code with AI

1. Install OpenCode:

    ```bash
    curl -fsSL https://opencode.ai/v2/install | bash
    ```

2. Create the OpenCode configuration directory and open the configuration file:

    ```bash
    mkdir -p ~/.config/opencode
    nano ~/.config/opencode/opencode.jsonc
    ```

3. Add the following to `opencode.jsonc`:

    ```jsonc
    {
      "$schema": "https://opencode.ai/config.json",
      "providers": {
        "amazon-bedrock": {
          "settings": {
            "region": "us-east-2"
          }
        }
      },
      "model": "amazon-bedrock/us.amazon.ergo-1.0"
    }
    ```

4. Run OpenCode:

    ```bash
    opencode
    ```

## Server

### 1.) Create Instance and Download Files

- a.) Set Up AWS EC2 instance: 
    - Ubuntu
    - t2.small (~$0.0023 / hour or ~$16 / month) (t2.micro takes too long to build)
    - Security Group (Note to self: I named mine `Website`):
        - SSH on 22
        - HTTP on 80
        - HTTPS on 443 (optional)
    - IAM Instance Profile: (Note to self: I named mine `ec2-s3access`) to connect EC2 to S3

- b.) Set up project
    - Connect to instance (e.g., EC2 Connect, SSH)
    - Create SSH for github
        - `ssh-keygen -t ed25519 -C "[email]"`
        - `eval "$(ssh-agent -s)"`
        - `ssh-add ~/.ssh/id_ed25519`
        - `cat ~/.ssh/id_ed25519.pub`
        - Paste output to [github SSH keys](https://github.com/settings/keys)
        - Test connection: `ssh -T git@github.com`
    - `sudo git clone https://github.com/spwhite1337/website.git`
    - `cd website`
    - `source initialization.sh` to download vim packages, docker, docker-compose, aws-cli, data from S3
        
### 2.) Serve App from EC2

- `cd website`
- Optional: Open a `tmux` session: `tmux new -s webserver` (attach later with `tmux attach -t webserver`)
- `sudo docker-compose up --build`
    - Optional: Test your app based on the public IP address on the EC2 (http only)

### 3.) Configure AWS

- Start with a EC2 server over HTTP (see Step 1-2) and a registered domain name (e.g., `scottpwhite.com`, I used Amazon Route 53 for domain registration).
- Make a "Target Group" in AWS. Register the EC2 instance hosting the website to the Target Group.
- Create a certificate in AWS Certificate Manager (ACM) for the domain name.
    - Create a DNS record(s) for the certificate in Route 53 (or other registry).
- Create an Application Load Balancer (ALB) that (i) redirects HTTP to HTTPS, (ii) forwards HTTPS requests (verified with the ACM certs) to the Target Group.
- Create DNS record for the ALB for the domain.
    - First time took a couple days for everything to sync and the domain to load reasonably fast.

Requests sent to `https://scottpwhite.com` (`http` redirects) will first go to the ALB which then 
forwards them (with SSL certification, auto-renewing) to the Target Group containing the EC2 instance 
running the site. If we need to change servers or add more we simply register them to the Target Group; no need to edit any DNS records.

### 4.) Future Work

At present, I serve the website on one instance with a docker-network with two containers: one for the frontend and another for the backend. For 
scalability, I should add another container for a database, repurpose the "Backend" container for models and API calls, then dedicate EC2 
instances for each component (e.g., one for frontend, one for data, one for models / APIs / LLMs). These will all be registered in the Target 
Group. 

The main downside is that this will ~triple my hardware costs. Not really worth it at this time. But once I productionalize my models and
gain some traction maybe it will be necessary...

