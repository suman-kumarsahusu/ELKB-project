ELKB-PROJECT
Centralized Logging and Monitoring on Kubernetes
Elasticsearch + Logstash + Kibana + Beats

FLOW CHART - HOW ELKB WORKS


App Pods (dly.yml)
   |
   | Creates Logs + Metrics
   v
Filebeat (beat.yml + b.yml) + Metricbeat (metricbeat.yaml)
   |
   | Collects Logs from /var/log/containers
   | Collects Metrics CPU, Memory, Disk from Kubernetes API
   v
Elasticsearch (elastic.yml)
   |
   | Stores Data as Index - filebeat-*, metricbeat-*
   | Port 9200
   v
Kibana (kibana.yml)
   |
   | Shows Dashboard, Graphs, Search
   | Port 5601
   v
YOU - http://localhost:5601

Other Files:
RBAC (rbac.yml) -> Gives Permission to Beats to see Pods/Nodes
Service (svc.yml) -> Gives Fixed IP to Elasticsearch and Kibana

EXPLAIN IN SIMPLE WORDS


1. dly.yml - App Deployment
Your demo app. It runs Pods. Pods create logs like User logged in, Error DB failed, and metrics like CPU 80 percent, Memory 500MB.

2. rbac.yml - Permission File
Beats need permission to see Pods and Nodes. Kubernetes gives NO permission by default.
So we create ServiceAccount + Role + RoleBinding.
Without this, Beats get Forbidden error.

3. beat.yml + b.yml - Filebeat - Log Collector
Filebeat reads log files from /var/log/containers/*.log
It converts each log line to JSON and sends to Elasticsearch on port 9200.

4. metricbeat.yaml - Metricbeat - Metrics Collector
Metricbeat runs as DaemonSet = 1 Pod on every Node.
It collects CPU, Memory, Disk, Pod Status every 10 seconds.
Sends to Elasticsearch.

5. elastic.yml - Elasticsearch - Database
This is the heart. It stores all logs and metrics.
It stores data as Index. Example filebeat-*, metricbeat-*.
It makes logs searchable. Port 9200.

6. svc.yml - Service
Service gives fixed IP to Pods. Pod IP changes on restart, Service IP never changes.
Elasticsearch Service = 9200
Kibana Service = 5601

7. kibana.yml - Kibana - Dashboard
Kibana is the UI. It connects to Elasticsearch and shows:
Discover - Search all logs
Visualize - Bar chart, Pie chart, Line graph
Dashboard - All graphs in one page
Open at http://localhost:5601

FILES


rbac.yml - Permission for Beats
elastic.yml - Elasticsearch Database
svc.yml - Service - 9200 / 5601
kibana.yml - Kibana UI
metricbeat.yaml - Metrics Collector
beat.yml + b.yml - Logs Collector
dly.yml - Demo App

HOW TO RUN


kind create cluster --name elkb-cluster
kubectl create namespace elkb
kubectl apply -f rbac.yml -n elkb
kubectl apply -f elastic.yml -n elkb
kubectl apply -f svc.yml -n elkb
kubectl apply -f kibana.yml -n elkb
kubectl apply -f metricbeat.yaml -n elkb
kubectl apply -f beat.yml -n elkb
kubectl apply -f b.yml -n elkb
kubectl apply -f dly.yml -n elkb
kubectl get pods -n elkb
kubectl port-forward svc/kibana 5601:5601 -n elkb

Open Browser: http://localhost:5601
In Kibana: Create Index Pattern filebeat-*, metricbeat-* -> Go to Discover

HOW TO ADD IMAGE IN REPO


Your folder should look like this:
ELKB-project/
  banner.png
  README.md
  elastic.yml
  kibana.yml
  ... all yml files

METHOD 1 - FROM GITHUB WEBSITE (PHONE / LAPTOP):

Step 1: Open github.com -> Login -> Open ELKB-project
Step 2: Click Add file -> Click Upload files
Step 3: Click choose your files -> Select your image banner.png
Step 4: Wait for upload 100 percent
Step 5: Scroll down -> Type commit message: add banner image
Step 6: Click Commit changes

METHOD 2 - FROM VS CODE / COMPUTER:

Step 1: Open ELKB-project folder in File Explorer
Step 2: Drag and Drop your image banner.png inside that folder
Step 3: In VS Code Terminal, run:
git add banner.png README.md
git commit -m "add banner image"
git push origin main

HOW TO SHOW IMAGE IN README:

Add this line at top of README.md:
![ELKB Architecture](banner.png)

Rule: Image name in README must be same as real file name.
If file is banner.png, write banner.png
If file is architecture.png, write architecture.png

To add 2 images:
![Banner](banner.png)
![Architecture](architecture.png)

And push both:
git add banner.png architecture.png README.md
git commit -m "add 2 images"
git push origin main

CHECK IF WORKING


kubectl get pods -n elkb
kubectl logs -l app=metricbeat -n elkb
kubectl exec -it <elasticsearch-pod> -n elkb -- curl localhost:9200/_cat/indices

If you see filebeat-* and metricbeat-* indices = SUCCESS

INTERVIEW - WHAT TO SAY


Q: What did you build?
A: Centralized logging and monitoring on Kubernetes. Beats collect logs and metrics, Elasticsearch stores, Kibana visualizes.

Q: Why RBAC?
A: Beats need Kubernetes API access to discover Pods. RBAC gives least-privilege permission.

Q: Why DaemonSet for Metricbeat?
A: 1 Pod per Node, so all Nodes covered automatically.

Q: Filebeat vs Metricbeat?
A: Filebeat = Logs (text), Metricbeat = Metrics (CPU, Memory numbers).

Q: Kibana shows No Data?
A: Check Pods -> Check Beats Logs -> Check Elasticsearch Indices -> Check Index Pattern in Kibana.

DELETE


kubectl delete namespace elkb
kind delete cluster --name elkb-cluster

Author: Suman Kumar Sahu | DevOps | Kubernetes | ELK
