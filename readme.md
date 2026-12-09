docker build -t employee-app:v1 .

docker images

minikube start --force

minikube image load employee-app:v1

kubectl apply -f kubernetes/namespace.yml

kubectl apply -f kubernetes/secret.yml

kubectl apply -f kubernetes/mysql-pvc.yml

kubectl apply -f kubernetes/mysql-deployement.yml

kubectl apply -f kubernetes/mysql-service.yml

kubectl exec -it deployment/mysql -n employee-project -mysql -uroot -p

# 'MyStrongPass123'

use employee_db;

create table employees(id int auto_increment primary key,
name varchar (50), salary decimal (10,2));

show tables;

exit

kubectl apply -f kubernetes/flask-deployment.yml

kubectl apply -f kubernetes/flask-service.yml





