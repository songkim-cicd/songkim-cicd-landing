# 설치

cicd 는 자기가 떠 있는 클러스터 **하나**에 배포해요. 웹 UI, git, `docker login` 은 `kubectl port-forward` 로 붙어요 (ClusterIP + NetworkPolicy).

## 준비

1. 이미지: `songkim-cicd-core` 에서 `docker build -t <레지스트리>/songkim-cicd:0.1.0 .` 후 push (처음 한 번은 외부 레지스트리).
2. 토큰: 긴 랜덤 문자열 (`openssl rand -hex 24`).
3. Service 의 고정 ClusterIP: 서비스 CIDR 안의 빈 IP (k3s 기본 `10.43.0.50`, kubeadm 은 `10.96.0.0/12` 대역).
4. 노드: containerd 가 `http://<ClusterIP>:8080` 에서 pull 하도록 (`hosts.toml` 또는 k3s `registries.yaml`).

## Helm

```sh
cd songkim-cicd-helm
helm install cicd . -n cicd --create-namespace \
  --set image.repository=<레지스트리>/songkim-cicd \
  --set token=$(openssl rand -hex 24)
```

## kustomize

```sh
cd songkim-cicd-kustomize/overlays/prod
cp cicd.env.example cicd.env       # CICD_TOKEN=...
# kustomization.yaml: images, clusterIP, 노드 CIDR 수정
kubectl apply -k .
```

## 접속

```sh
kubectl -n cicd port-forward svc/cicd 8080:8080
kubectl -n cicd exec cicd-0 -- cat /data/initial-admin-password   # 첫 admin 비밀번호
```

http://localhost:8080 에서 로그인하고 비밀번호를 바꾸면 끝.

## 먼저 구경만

`songkim-cicd-core` 에서 `docker compose up -d` (k3s 포함) → http://localhost:8080

[← 처음으로](index.md)
