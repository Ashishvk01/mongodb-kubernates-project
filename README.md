Project flow:


Step 1: Create a Secret file with type: Opaque, containing the username and password.

Step 2: Apply the secret file. kubectl apply -f mongodb-secret.yaml

Step 3: Create a deployment file for MongoDB and reference the secret in the env section of the deployment file.

Step 4: Apply the deployment file. kubectl apply -f mongodb-deployment.yaml

Step 5: Create a service file for MongoDB by adding --- at the bottom of the deployment file and writing the service configuration below it.

Step 6: Apply the service file. kubectl apply -f mongodb-service.yaml

Step 7: Create a ConfigMap file and reference the MongoDB service name inside it.

Step 8: Apply the ConfigMap file first before the express deployment. kubectl apply -f mongodb-configmap.yaml

Step 9: Create a MongoDB Express deployment file and reference both the ConfigMap for the service name and the Secret for the username and password in the env section.

Step 10: Apply the MongoDB Express deployment file. kubectl apply -f mongo-express.yaml

Step 11: Create a service file for MongoDB Express by adding --- at the bottom of the MongoDB Express deployment file and writing the service configuration below it. Set type: LoadBalancer and nodePort: 30000 to make it accessible externally.

Step 12: Apply the service file. kubectl apply -f mongo-express-service.yaml

Step 13: Open the service in the browser. minikube service mongodb-express-service

Step 14: Enter the default credentials in the browser login prompt. username: admin password: pass
