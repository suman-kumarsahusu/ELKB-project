Set-Content README.md @'
# ELKB-PROJECT

Elasticsearch, Logstash, Kibana & Beats on Kubernetes (Kind).

## Files
- rbac.yml - RBAC for Beats
- elastic.yml - Elasticsearch
- svc.yml - Service
- kibana.yml - Kibana
- metricbeat.yaml - Metricbeat
- beat.yml - Beat for logs
- dly.yml - Deployment
- b.yml - Beat config

## Run
kubectl create namespace elkb
kubectl apply -f rbac.yml -n elkb
kubectl apply -f elastic.yml -n elkb
kubectl apply -f svc.yml -n elkb
kubectl apply -f kibana.yml -n elkb
kubectl apply -f metricbeat.yaml -n elkb
kubectl apply -f beat.yml -n elkb
kubectl apply -f b.yml -n elkb
kubectl apply -f dly.yml -n elkb

## Check
kubectl get pods -n elkb
kubectl port-forward svc/kibana 5601:5601 -n elkb
'@
