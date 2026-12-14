# songkim-cicd 0.1.0

**작지만 빠진 것 없는 GitOps CI/CD.** 강의, 개인 프로젝트, 작은 팀을 위해 소스, CI, 이미지 레지스트리, GitOps 배포를 Rust 바이너리 하나에 담았어요. GitLab, Harbor, Argo CD 를 따로 띄우지 않고도 `git push` 부터 클러스터 배포까지 전체 흐름을 한 화면에서 보고 배워요.

- GitOps: 빌드가 끝나면 이미지 태그를 배포 설정(kustomize) 레포지토리에 커밋하고, 그 커밋을 클러스터에 맞춰요
- 멀티 클러스터: cicd 가 있는 클러스터가 `main`, kubeconfig 로 클러스터를 더 붙이고 앱마다 `cluster:` 로 골라요
- 바이너리 약 11MB, 웹 UI 내장, 데이터는 폴더 하나 (git 레포, 레지스트리, 로그, SQLite)
- 15개 언어, 라이트/다크 테마
- 이미지: `docker.io/kimc1992/songkim-cicd:0.1.0`

[디자인 버전](./) · [설치하기](install.md) · [Helm 차트](install.md#helm) · [kustomize](install.md#kustomize)

---

## 소스: 그룹 = 네임스페이스 + 소스코드 + 이미지 + 배포 설정

그룹마다 **소스코드 레포지토리**, **배포 설정(kustomize) 레포지토리**, **Pages 레포지토리**, 이미지와 네임스페이스가 한 목록에 보여요.

![소스 화면](images/01-source.png)

## 어디서든 흐름 막대로 이동

어느 화면에서든 위쪽에 그 그룹의 **소스 → CI → 이미지 → 배포 → 모니터링** 이 붙어서 한 번에 옮겨 다녀요.

![레포 화면](images/02-repo.png)

## CI: push 하면 파이프라인

`.gitlab-ci.yml` (GitLab 문법) 이나 `.cicd.yml` 을 그대로 써요. 파이프라인 하나 = 쿠버네티스 Pod 하나, 이미지는 rootless BuildKit 으로 빌드하고 레지스트리 캐시를 써요. 로그는 실시간.

![파이프라인](images/03-pipeline.png)

## CD: kustomize 레포가 곧 배포 상태

빌드가 끝나면 새 이미지 태그를 배포 설정 레포지토리에 커밋하고, cicd 가 `kubectl apply -k` 로 배포해요. 리소스 트리, Git↔클러스터 Diff, Sync 히스토리, 롤백, 자동 Sync, 드리프트 감시까지.

![배포 상세](images/04-cd.png)

## 모니터링

노드·namespace·Pod 의 CPU/메모리/재시작과 최근 6시간 그래프. 네임스페이스를 누르면 그 그룹만 걸러 봐요.

![모니터링](images/05-monitor.png)

## 내장 레지스트리

Harbor 대신 내장 OCI 레지스트리. 폴더 → 레포지토리 → 아티팩트(레이어, 빌드 히스토리, Pull 수). 오래된 태그는 자동 정리. 클러스터 노드는 읽기 전용 자격증명으로만 pull 해요.

![레지스트리](images/06-registry.png)

## 새 레포지토리 마법사

Java(Spring Boot), Node.js, Rust, Python, Go 중 하나를 고르면 소스코드 레포지토리 + 배포 설정 레포지토리 + 파이프라인을 만들고 첫 배포까지 해요. 이름이 그대로 네임스페이스가 되고, 바꿀 수도 있어요.

![마법사](images/07-wizard.png)

## 소스코드 없는 배포 (오픈소스 이미지)

`nginx`, `redis` 처럼 이미지만 있는 경우는 **Existing image** 를 고르면 배포 설정 레포지토리만 만들어 바로 배포해요. 버전은 배포 설정 레포지토리의 이미지 태그만 바꾸면 돼요.

![소스 없는 프로젝트](images/08-oss.png)

## 빠른 검색

`/` 또는 `Ctrl+K` 로 그룹, 레포지토리, 배포, 네임스페이스를 바로 찾아요.

![검색](images/09-search.png)

## 다크 모드

시스템 설정을 따르거나 직접 고를 수 있어요. 로그와 코드 패널은 두 테마 모두 어둡게.

![다크 모드 소스](images/dark-01-source.png)

![다크 모드 배포](images/dark-04-cd.png)

## 커지면 외부 도구로 이어 쓰기

작을 땐 이 서버 하나와 클러스터 하나로 충분해요. 커지면 그룹 화면의 **외부 도구로 이어 쓰기** 에서 영역별로 옮겨요.

- 소스코드 → GitLab / GitHub: 모든 브랜치와 태그 push (강제 push·삭제 없음)
- CI → GitLab CI (파일 그대로 + 빌드 스크립트) / GitHub Actions (workflow 로 변환)
- 이미지 → Harbor 등 OCI 레지스트리로 태그 복사
- 배포 → Argo CD Application · AppProject YAML, 환경마다 다른 클러스터 지정

![외부 도구로 이어 쓰기](images/v17-08-move.webp)

## Pages

이 페이지도 cicd 가 직접 보여주고 있어요. `.cicd.yml` 에 `pages: {}` 가 있는 레포(또는 이름이 `-pages` 로 끝나는 레포)는 `/pages/<레포>/` 에서 사이트가 돼요. 레포와 같은 권한으로 보호되고, 스크립트는 막혀 있어요.

---

| 레포 | 내용 |
|---|---|
| `songkim-cicd-core` | 서버(Rust) + 웹 UI(React/TS/Tailwind), Dockerfile, docker compose 데모 |
| `songkim-cicd-helm` | 클러스터 설치용 Helm 차트 |
| `songkim-cicd-kustomize` | 같은 설치를 kustomize 로 |
| `songkim-cicd-landing` | 이 사이트 |
