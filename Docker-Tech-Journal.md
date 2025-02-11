<html><head></head><body><h1>Docker Lab Tech Journal</h1>
<h2><strong>Introduction</strong></h2>
<p>This journal documents the setup and configuration of a Docker-based environment on an Ubuntu 20.04 cloud server. The lab covers networking, user permissions, Docker and Docker Compose installation, containerized applications, and a WordPress deployment. Each section details the steps taken, configurations applied, and deliverables achieved.</p>
<hr>
<h2><strong>1. Configuring Networking and Hostname</strong></h2>
<h3><strong>Setting a Static IP with Netplan</strong></h3>
<p>To configure a static IP address, I modified the Netplan configuration file at <code inline="">/etc/netplan/00-installer-config.yaml</code>:</p>
<pre><code class="language-yaml">network:
  ethernets:
    ens160:
      dhcp4: no
      addresses: [10.0.5.12/24]
      gateway4: [10.0.5.2]
      nameservers:
        addresses: [10.0.5.5]
  version: 2
</code></pre>
<p>After saving the file, I applied the changes using:</p>
<pre><code class="language-bash">sudo netplan apply
</code></pre>
<hr>
<h2><strong>2. Creating a Named Sudo User and Configuring SSH</strong></h2>
<p>I created a named sudo user and assigned necessary permissions:</p>
<pre><code class="language-bash">sudo adduser galen
sudo usermod -aG sudo galen
</code></pre>
<p>To verify the user’s group membership:</p>
<h2><strong>3. Installing Docker and Docker Compose</strong></h2>
<p>I followed the DigitalOcean guide to install Docker:</p>
<pre><code class="language-bash">sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
apt-cache policy docker-ce
sudo apt install docker-ce
</code></pre>
<p>Enabled and verified the service:</p>
<pre><code class="language-bash">sudo systemctl enable --now docker
sudo systemctl status docker
</code></pre>
<p>Checked the Docker version:</p>
<pre><code class="language-bash">docker --version
</code></pre>
<p>Installed Docker Compose:</p>
<pre><code class="language-bash">sudo apt install -y docker-compose
</code></pre>
<p>Checked the version:</p>
<pre><code class="language-bash">docker-compose --version
</code></pre>
<hr>
<h2><strong>4. Running and Understanding Docker Hello-World</strong></h2>
<p>I executed the following command:</p>
<pre><code class="language-bash">docker run hello-world
</code></pre>
<h3><strong>Explanation:</strong></h3>
<ul>
<li>Docker checked for the <code inline="">hello-world</code> image locally.</li>
<li>Since it was not found, it pulled the image from Docker Hub.</li>
<li>The container executed and displayed the welcome message before exiting.</li>
</ul>
<hr>
<h2><strong>5. Arch Linux Container and Kernel Version Comparison</strong></h2>
<p>I pulled and ran an Arch Linux container with:</p>
<pre><code class="language-bash">docker run --rm archlinux /bin/echo "HELLO SYS265 SNOWY DAYS"
</code></pre>
<p>To check kernel versions:</p>
<pre><code class="language-bash">uname -a   # On the host
</code></pre>
<p>Inside an Ubuntu container:</p>
<pre><code class="language-bash">docker run -it ubuntu bash
uname -a
</code></pre>
<h3><strong>Observation:</strong></h3>
<p>The containerized Ubuntu had the same kernel as the host because Docker containers share the host's kernel.</p>
<hr>
<h2><strong>6. Deploying and Accessing a Python Web Application</strong></h2>
<p>I ran the application using:</p>
<pre><code class="language-bash">docker run -d -P docker/getting-started
</code></pre>
<p>To identify the mapped port:</p>
<pre><code class="language-bash">docker ps
</code></pre>
<hr>
<h2><strong>7. Deploying WordPress Using Docker Compose</strong></h2>
<p>Downloaded a docker compose <code inline="">docker-compose.yml</code> file:</p>
<p>Deployed using:</p>
<pre><code class="language-bash">docker-compose up -d
</code></pre>
<p>Accessed WordPress via <code inline="">http://docker01-yourname/</code> and completed installation with course reference.</p>
<hr>
<h2><strong>8. Summary of Key Docker Commands</strong></h2>

Command | Description
-- | --
docker run -d -P image | Run container in detached mode with published ports
docker ps | List running containers
docker stop <container_id> | Stop a running container
docker rm <container_id> | Remove a container
docker images | List downloaded images
docker-compose up -d | Start services using Docker Compose
docker-compose down | Stop and remove services


<hr>
<h2><strong>Conclusion and Reflections</strong></h2>
<p>This lab provided hands-on experience configuring an Ubuntu-based Docker environment. Key takeaways included:</p>
<ul>
<li>Understanding Netplan and hostname persistence.</li>
<li>Properly configuring a sudo user and securing SSH access.</li>
<li>Deploying and managing containerized applications.</li>
<li>Using Docker Compose for multi-container setups.</li>
</ul>