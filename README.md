

## 👋 Hi, I’m Catharina 
- 👀 I’m interested in DevOps, Cloud Native concepts, and creating interactive web apps and one-page websites.
- 🌱 I’m currently learning Kubernetes and Terraform.
- 💬 still learning DevOps, Cloud Native, CI/CD, and web development.
- 📫 How to reach me: [LinkedIn](https://www.linkedin.com/in/catharina-kaltenbach-64688a15a/)

## 🛠️ Skills and Technologies
- **Languages**: JavaScript, HTML, CSS and CSS framework (bootstrap)
- **DevOps Tools**: Docker, Kubernetes, Jenkins, Vagrant etc.
- **Cloud Providers**: AWS, Google Cloud Platform, Digital Ocean
- **Web Development**: Vue.js, Node.js
- **I am certified ( CCNA, AWS Solutions Architect, CompTIA Linux+, Microsoft Azure, Kubernetes KCA and KCS )

## 📂 Projects and Portfolio

### Project 1: Deploy an Application Using the Kubernetes Dashboard
- https://github.com/ckaltenbach904/k8s-wordpress-mysql-dashboard.git
- A multi-tier WordPress + MySQL application is deployed on a single-node kubeadm cluster (Hetzner Cloud, Ubuntu), with a dedicated namespace, resource quotas, role-based access, NFS-backed persistent volumes, a Secret, a ConfigMap and the Kubernetes Dashboard.
- instead of using AWS or setting up EC2 instances, I use Hetzner VPS due to setup easiness ( VPC, Subnets, Security Group, Gateway etc )
- 🔒 I care about security: no secrets, keys or tokens in my repos
- ⚠️ Security note: kubeconfig files are stored in this repository or shown in the screenshots. The real MySQL Secret is created     with kubectl create secret and       is never committed. The lab server has been deleted.
- 🛡️ Servers are firewalled, dashboards only via SSH tunnel
  
### Project 2: Voting Application (cats vs dogs) with Docker Swarm
- https://github.com/ckaltenbach904/docker-swarm-voting-app.git
- A multi-service voting application is deployed as one Docker Swarm stack on a Hetzner Cloud VPS (manager node), with overlay networks, a persistent volume, replicated services and the Docker Visualizer for monitoring.
- ⚠️ Security note: the server's IP address, host names and the Swarm join token are replaced with placeholders (<SERVER-IP>, vps-node) in this repository, the documents and the screenshots.

### Project 3: Application Metrics Monitoring – Java + Prometheus + Grafana
- https://github.com/ckaltenbach904/monitoring-prometheus-grafana-java.git
- A Java (Spring Boot) book API publishes custom metrics with Micrometer. Prometheus scrapes them, and a Grafana dashboard shows API requests, response times and stock levels in real time. Everything runs with Docker Compose on a Hetzner Cloud VPS.
- 🔒 Security note: the server's IP address, host and firewall names and the Grafana admin password are not included in this repository, the documents or the screenshots. Placeholders such as <SERVER-IP> and vps-node are used instead. The real password lives only in a .env file on the server, which is excluded by .gitignore.

### Project 4: [Interactive Web App](/)
- Description: A responsive and interactive web application for managing personal tasks.
- Technologies: React, Node.js, MongoDB.

### Project 5: [One-Page Website](https://github.com/ckaltenbach904/nang_thai)
- https://nangthaimassage-nauheim.de/
- Description: A sleek and modern one-page website for a local business.
- Technologies: HTML, CSS, JavaScript.
- Secure Website by adding secure headers ( for netlify & local testing )

### Project 6: Configuration Management with Ansible and Terraform
- https://github.com/ckaltenbach904/html_demo_site-main.git
- An Ansible playbook deploys a static web application (DigitalOcean's open-source demo site) to a remote Nginx server on a Hetzner Cloud VPS (Ubuntu).
- For security, the server IP, host names and personal details are replaced with placeholders (<SERVER-IP>, user@laptop).

### Project 7: React Apps (frontend) with Weather + Time + Menu Nav
- https://menu-weather1.netlify.app/
- Description: A sleek and modern multi-page website for a small imbiss
  
## 📢 Contact
Feel free to contact me via [LinkedIn](https://www.linkedin.com/in/catharina-kaltenbach) for any inquiries or collaborations.

<!---
ckaltenbach904/ckaltenbach904 is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
