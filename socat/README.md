# 🚀 Kubernetes Cross-Namespace DB Access Guide

권한이 없는 타겟 네임스페이스(`Target NS`)의 데이터베이스에, 권한이 있는 네임스페이스(`My NS`)를 경유하여 로컬 PC에서 접속하는 방법입니다.

## 📋 시나리오
* **목표:** Windows PC/MAC(DBeaver)에서 VirtualMachine OR Conainer를 경유하여 K8s 클러스터 내 다른 네임스페이스에 있는 `airflow-postgresql` 서비스에 접속하고 싶음. 
* **제약 사항:**
    1. 타겟 네임스페이스(`airflow-ns`)에 대한 Pod 생성/접근 권한이 없음.
    2. `kubectl port-forward`는 Service가 아닌 Pod(또는 Selector가 있는 Service)가 필요함.
    3. NodePort로 포트를 Open 할 수 없는 상황 
* **해결책:** 권한이 있는 네임스페이스(`my-ns`)에 중계용 파드(`socat`)를 띄워 트래픽을 포워딩함.

## 🏗️ 아키텍처
`Host PC` -> `VM | Container` -> `My Ns Service` -> `My Ns Proxy Pod` -> `Target NS Service` -> `Target NS Pod`

## 🛟 상황
- Airflow와 함께 기동되는 PostgreSQL에 접근하고 싶은데, 다른 네임스페이스 + ClusterIP로 띄워져 있어 접근이 불가능 할 때 임시로 접근하는 방법

---

## 🛠️ 단계별 설정 가이드

### 1. 중계용 Serivce, Pod (Proxy Pod) 생성
- 권한이 있는 네임스페이스에 `socat` 이미지를 사용하는 파드를 생성하여 타겟 서비스로 트래픽을 토스합니다.
- `~/socat/socat.ymal` 참고

### 2. VM | Container 에서 port forwarding
- 생성한 중계 파드(postgres-proxy-pod)에 로컬 포트를 연결합니다. 외부(Windows PC)에서 접속할 수 있도록 0.0.0.0 주소를 사용합니다.
```
kubectl port-forward svc/{service_name} {local_port}:{service_port} --address 0.0.0.0 -n {my_namespace}

ex) kubectl port-forward svc/postgres-proxy-svc 5432:5432 --address 0.0.0.0 -n my_namespace
```

### 주의 사항
1. kubectl port-forward 실행 시 에러 발생
   - 에러: unable to listen on any of the requested ports
   - 해결: 이미 5432 포트가 사용 중일 수 있음. 다른 포트(예: 5433)를 사용하거나 기존 프로세스 종료. 

2. VM | Container port 확인
   - `telnet {ip} {port}`

3. VM -> service는 붙으나 Host PC -> VM 으로 붙지 못하는 상황
   - 방화벽 확인
    ```
    sudo ufw status 
   sudo ufw allow {port}/tcp
    ```
    