# Resource
* [NGINX Ingress Controller Official Docs](https://kubernetes.github.io/ingress-nginx/)

<br/><br/>

# Installation
before using `ingress-nginx`, need to execute this first
```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.1.1/deploy/static/provider/cloud/deploy.yaml
```

<br/><br/>

# Use cases

## External Authentication
![image](https://user-images.githubusercontent.com/5511042/150347323-d22cdbc1-dda2-4d78-b732-dcd19d0905d8.png)

### Example
* [timowang1991 / nginx-ingress-auth-url-test](https://github.com/timowang1991/nginx-ingress-auth-url-test)

### Reference
* [ingress-nginx user guide](https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations/#external-authentication)
* [Authenticate requests to apps on kubernetes using Nginx-Ingress and an AuthService.](https://medium.com/@ankit.wal/authenticate-requests-to-apps-on-kubernetes-using-nginx-ingress-and-an-authservice-37bf189670ee)


<br/><br/>

## CORS
* [Kusk: Configuring your Ingress Controller for CORS with OpenAPI](https://kubeshop.io/blog/kusk-configuring-your-ingress-controller-for-cors-with-openapi)