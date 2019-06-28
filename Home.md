Welcome to the tng-industrial-pilot wiki!

# NS2

<< here goes content for the original NS2 from MP and SS >>

# Extended NS2

The goal now is to add a security barrier to NS2 in order to be able to identify an attack and protect NS2 against that threat. The original NS2 was built of MDC + EAE + CC. The extended NS2 added SELK (Suricata/Filebeat + Logstash + Elasticsearch + Kibana) as shown in the picture.

![MDC w/ SELK](https://dl-web.meocloud.pt/dlweb/5xyJ5O4PDOvwfTlnn2bKbg/download/CTE/5GTANGO/smp/40.png?public=efce53bf-4425-4c14-bfdc-295c0ec55701)

The extended NS2 offers two deliverable:

a) a TNG package for SP onboarding and deployment

b) a K8s deployment directory for manual deployment to a k8s cluster

## TNG package for SP onboarding and deployment

`$ cd ./tng-industrial-pilot/sdk-projects/tng-smpilot-ns2-k8s-eids`

// create the package 

`$ tng-pkg -p ./`

// onboard the package

`$ curl -X POST http://int-sp-ath.5gtango.eu:32002/api/v3/packages -F "package=@./eu.5gtango.tng-smpilot-ns2-k8s-mdc-eids.0.1.tgo" -vvv -H 'content-type:multipart/form-data'`

// confirm that the '.tgo' package is onboarded to the SP

`$ curl  http://int-sp-ath.5gtango.eu:32002/api/v3/packages`

// Now, go to the SP web application and run the package to instantiate it to the defined VIM

// You can ask for you Request by asking the API

`$ curl  http://int-sp-ath.5gtango.eu:32002/api/v3/requests`

// Finally, you will see the instantiated resources on the SP (and even on the Openstack or Kubernetes dashboard, if you have access to that)

## manual deployment to a k8s cluster

`$ cd ./tng-industrial-pilot/k8s/ns2/e-ids-v2/`

// deploy to cluster

`$ kubectl apply -f ./`

// confirm the deployed resources

`$ kubectl get deploy`

// get the external IP address of Kibana visualizer

`$ kubectl get svc | grep kibana`

// finally, point your browser to the Kibana URL

`http://<KIBANA_IPADDR>:5601`