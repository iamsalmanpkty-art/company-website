<div align="center">

# Automated CI/CD Pipeline Using Jenkins
### Separate Build & Deployment Servers on AWS EC2

<p>
  <img src="https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS EC2"/>
  <img src="https://img.shields.io/badge/Ubuntu-Linux-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu"/>
  <img src="https://img.shields.io/badge/Java-21-007396?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21"/>
  <img src="https://img.shields.io/badge/Jenkins-2.580.3-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins"/>
  <img src="https://img.shields.io/badge/Docker-Container-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Nginx-Alpine-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx"/>
</p>

<p>
  <b>Zoople Technologies – DevOps Practical Project 02</b><br/>
  Built &amp; Documented by <b>Muhammed Salman</b>
</p>

</div>

---

## Project Overview
This project implements an end-to-end, **automated CI/CD pipeline** for a static Company Landing Page (<b>NovaCloud Solutions</b>) using **Jenkins** across **three separate AWS EC2 Ubuntu servers**.

Whenever code changes are committed to GitHub, Jenkins orchestrates a two-agent declarative pipeline:
- The **Build Server** checks out the code, builds the Docker image on `nginx:alpine`, and pushes versioned images to Docker Hub.
- The **Deployment Server** pulls the latest image from Docker Hub, replaces the old container, runs Nginx on port `9090:80`, and verifies the live website with `curl`.

---

## Three-Server Architecture

```text
GitHub (main) ──► Jenkins Controller (jenkins-server :8080)
                        │
                        ├──► Build Agent (build-server)
                        │      • Checkout from GitHub
                        │      • docker build (:BUILD_NUMBER & :latest)
                        │      • docker login (Jenkins Credentials)
                        │      • docker push ──► Docker Hub
                        │
                        └──► Deploy Agent (deploy-server)
                               • docker pull (:latest)
                               • Stop & remove old container
                               • docker run -p 9090:80
                               • Verify with docker ps & curl (:9090)
```

<br/>

<table>
  <thead>
    <tr>
      <th align="left">Server</th>
      <th align="left">Role</th>
      <th align="left">Specs</th>
      <th align="left">Main Responsibilities</th>
      <th align="center">Exposed Port</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><code>jenkins-server</code></strong></td>
      <td>Jenkins Controller</td>
      <td>4 GB RAM, 30 GB EBS, Java 21</td>
      <td>Pipeline management, credentials, dispatches jobs</td>
      <td align="center"><code>8080</code></td>
    </tr>
    <tr>
      <td><strong><code>build-server</code></strong></td>
      <td>Jenkins Agent</td>
      <td>4 GB RAM, 30 GB EBS, Java 21</td>
      <td>Git checkout, Docker build, Docker Hub push</td>
      <td align="center">SSH Agent</td>
    </tr>
    <tr>
      <td><strong><code>deploy-server</code></strong></td>
      <td>Jenkins Agent</td>
      <td>4 GB RAM, 30 GB EBS, Java 21</td>
      <td>Docker pull, container swap, live hosting (<code>curl</code> check)</td>
      <td align="center"><code>9090</code></td>
    </tr>
  </tbody>
</table>

<blockquote>
  <p><strong>Design Rule:</strong> The Jenkins controller never builds images or runs the app container. The build server never hosts the app container. The deployment server never builds images.</p>
</blockquote>

<hr/>

<h2>📂 Repository Structure</h2>

<pre><code>company-website/
├── screen shots/   # Pipeline execution and deployment screenshots
├── index.html      # Responsive Company Landing Page (HTML5)
├── style.css       # Modern stylesheet with media queries (CSS3)
├── Dockerfile      # Lightweight nginx:alpine image definition
├── Jenkinsfile     # Two-agent declarative CI/CD pipeline
└── README.md       # Project documentation</code></pre>

<hr/>

<h2>🐳 Dockerfile</h2>

<pre><code>FROM nginx:alpine
COPY index.html style.css /usr/share/nginx/html/
EXPOSE 80</code></pre>

<ul>
  <li>Uses the official lightweight <strong><code>nginx:alpine</code></strong> image.</li>
  <li>Copies static assets into <code>/usr/share/nginx/html/</code>.</li>
  <li>Exposes internal container port <strong><code>80</code></strong>, mapped to host port <strong><code>9090</code></strong> (<code>-p 9090:80</code>) during deployment.</li>
</ul>

<hr/>

<h2>⚙️ Jenkins Pipeline Stages (9 Stages)</h2>

<table>
  <thead>
    <tr>
      <th align="center">#</th>
      <th align="left">Stage</th>
      <th align="left">Runs On</th>
      <th align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td><strong>Checkout</strong></td>
      <td><code>build-server</code></td>
      <td>Clones the <code>main</code> branch from GitHub</td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td><strong>Docker Image Build</strong></td>
      <td><code>build-server</code></td>
      <td>Builds <code>salmanu87/company-website:$BUILD_NUMBER</code> &amp; <code>:latest</code></td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td><strong>Docker Hub Login</strong></td>
      <td><code>build-server</code></td>
      <td>Authenticates using <code>dockerhub-credentials</code> (secret masked)</td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td><strong>Docker Image Push</strong></td>
      <td><code>build-server</code></td>
      <td>Pushes both tags to Docker Hub &amp; executes <code>docker logout</code></td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td><strong>Check Deployment Server</strong></td>
      <td><code>deploy-server</code></td>
      <td>Verifies <code>hostname</code> and <code>docker --version</code></td>
    </tr>
    <tr>
      <td align="center">6</td>
      <td><strong>Pull Latest Image</strong></td>
      <td><code>deploy-server</code></td>
      <td>Pulls <code>salmanu87/company-website:latest</code></td>
    </tr>
    <tr>
      <td align="center">7</td>
      <td><strong>Stop Old Container</strong></td>
      <td><code>deploy-server</code></td>
      <td>Stops &amp; removes existing container safely (<code>|| true</code>)</td>
    </tr>
    <tr>
      <td align="center">8</td>
      <td><strong>Run New Container</strong></td>
      <td><code>deploy-server</code></td>
      <td>Runs container with <code>--restart unless-stopped -p 9090:80</code></td>
    </tr>
    <tr>
      <td align="center">9</td>
      <td><strong>Verify Deployment</strong></td>
      <td><code>deploy-server</code></td>
      <td>Checks <code>docker ps</code> and runs <code>curl -fsS http://localhost:9090</code></td>
    </tr>
  </tbody>
</table>

<hr/>

<h2>🔒 Security Best Practices Applied</h2>

<ul>
  <li><strong>Zero Hardcoded Secrets:</strong> Docker Hub Personal Access Token stored securely in Jenkins Credentials (<code>dockerhub-credentials</code>).</li>
  <li><strong>Private Network Agent Communication:</strong> Jenkins connects to <code>build-server</code> and <code>deploy-server</code> over SSH using AWS Private IPs.</li>
  <li><strong>Minimal Attack Surface:</strong> Docker daemon TCP ports (<code>2375</code> / <code>2376</code>) remain closed.</li>
</ul>

<hr/>

<h2>🛠️ Challenges &amp; Fixes</h2>

<ol>
  <li><strong>Jenkins GPG Key Error on Ubuntu (<code>NO_PUBKEY 7198F4B714ABFC68</code>):</strong> Fixed by switching from <code>jenkins.io-2023.key</code> to <code>jenkins.io-2026.key</code> and installing Jenkins <code>2.580.3</code>.</li>
  <li><strong>Missing Space in <code>docker run</code> Flag (Build #1 Failure):</strong> <code>-p 9090:80$IMAGE_NAME:latest</code> caused Docker to treat the whole string as a port mapping. Fixed the spacing (<code>-p 9090:80 $IMAGE_NAME:latest</code>), committed to GitHub, and Build <code>#2</code> succeeded cleanly.</li>
</ol>

<hr/>

<h2>🔄 Automatic Update Test</h2>

<p>To verify end-to-end automation:</p>

<ol>
  <li>Edited the main <code>&lt;h1&gt;</code> heading in <code>index.html</code> directly on GitHub.</li>
  <li>Triggered Jenkins <strong>Build <code>#3</code></strong>.</li>
  <li>Verified all 9 stages passed and the updated heading appeared live at <code>http://&lt;DEPLOYMENT-PUBLIC-IP&gt;:9090</code>.</li>
</ol>

<hr/>

<h2>🔗 Links</h2>

<ul>
  <li><strong>GitHub Repository:</strong> <a href="https://github.com/iamsalmanpkty-art/company-website">iamsalmanpkty-art/company-website</a></li>
  <li><strong>Docker Hub Repository:</strong> <a href="https://hub.docker.com/r/salmanu87/company-website">salmanu87/company-website</a></li>
</ul>

<div align="center">
  <br/>
  <sub>If you found this project helpful, feel free to ⭐ the repository!</sub>
</div>
