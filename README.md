# ps-dz5.7
PurpleSchool DZ 5.7

```
vg @ubu24srv: ~/purpleschool/ps-dz5.7 git(dz)
$ cat index.html    
<h1>Purplescool</h1>  
<p>ДЗ 4.11</p>

$ cat Dockerfile    
FROM nginx:alpine  
COPY ./index.html /usr/share/nginx/html/index.html  
COPY ./default.conf /etc/nginx/conf.d/default.conf   
EXPOSE 80

$ d build . -t mynginx  
DEPRECATED: The legacy builder is deprecated and will be removed in a future release  
.  
           Install the buildx component to build images with BuildKit:  
           https://docs.docker.com/go/buildx/  
  
Sending build context to Docker daemon   68.1kB  
Step 1/4 : FROM nginx:alpine  
---> 4a86014ec699  
Step 2/4 : COPY ./index.html /usr/share/nginx/html/index.html  
---> e6d20b149973  
Step 3/4 : COPY ./default.conf /etc/nginx/conf.d/default.conf  
---> 2101effe14ed  
Step 4/4 : EXPOSE 80  
---> Running in adde7f70947f  
---> Removed intermediate container adde7f70947f  
---> c07d22971c55  
Successfully built c07d22971c55  
Successfully tagged mynginx:latest

$ d run -d -p 8081:80 mynginx  
f78fb963b46f7b06ff1cdc15cb307c9561c7356ace178b62084ee87d91ba948a

vg @ubu24srv: ~/purpleschool/ps-dz5.7 git(dz)  
$ curl localhost:8081  
<h1>Purplescool</h1>  
<p>ДЗ 4.11</p>
```
