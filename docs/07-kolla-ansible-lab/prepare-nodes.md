---
type: lab-guide
title: 노드 준비 (cloud-init, clone)
category: 07-kolla-ansible-lab
tags: [kolla-ansible, proxmox]
status: draft
source_note: "대분류 5. Proxmox + Kolla-Ansible 배포 (0622~0628)"
last_updated: 2026-07-18
---

# 노드 준비

## 목표

Kolla-Ansible 배포에 필요한 VM들(LB, Controller, Compute, Storage)을
준비하고, 배포 전 공통 설정을 맞춘다.

## 사전 환경 (Baseline)

| 항목 | 기준 |
| --- | --- |
| OS | Ubuntu 24.04 LTS (Kolla-Ansible 22.x는 24.04만 지원) |
| 버전/branch | Kolla-Ansible 22.0.0 |
| 리소스(CPU/RAM/Disk) | 아래 표 참고 |
| 네트워크 모드 | 2-NIC (관리망 + 외부망) |

## 단계별 절차

### 1. VM 스펙 (예시)

| VM 역할 | 수량 | CPU | RAM | 디스크 | CPU Type |
| --- | --- | --- | --- | --- | --- |
| Deploy host (LB) | 1대 | 1 | 1GB | 10GB | 기본 |
| Controller | 3대 | 2 | 4GB | 40GB | 기본 |
| Compute | 2대 | 2 | 3.5GB | 50GB | **host**(중첩 가상화) |
| Storage | 1대 | 1 | 4GB | OS 20GB + 데이터용 추가 디스크 | 기본 |

> Proxmox에서 VM 생성 시 `Set up this disk as an LVM group`은
> 해제한다 (Kolla는 Docker 기반이라 불필요).

### 2. 모든 VM 공통 설정

```bash
sudo apt update && sudo apt upgrade -y

# 외부망 NIC를 IP 없이 UP 상태로만 (Controller/Compute 노드)
sudo tee /etc/netplan/51-ens19.yaml <<'EOF'
network:
  version: 2
  ethernets:
    ens19:
      dhcp4: false
      dhcp6: false
EOF
sudo chmod 600 /etc/netplan/51-ens19.yaml
sudo netplan apply

# passwordless sudo (Ansible 자동화용)
echo "$USER ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/$USER

# NIC 이름 확인
ip -br a
```

### 3. Deploy Host에서 SSH 키 배포

```bash
ssh-keygen -t rsa -b 4096 -N ""
for host in <controller-ips> <compute-ips> <storage-ip>; do
  ssh-copy-id -i ~/.ssh/id_rsa.pub ubuntu@$host
done
```

### 4. Kolla-Ansible 설치 (Deploy Host)

```bash
python3 -m venv /opt/kolla-venv
source /opt/kolla-venv/bin/activate

pip install kolla-ansible==22.0.0 'ansible-core>=2.16,<2.20'

mkdir -p /etc/kolla
cp $(python3 -c "import kolla_ansible; print(kolla_ansible.__file__.replace('__init__.py',''))")etc/kolla/globals.yml /etc/kolla/
cp $(python3 -c "import kolla_ansible; print(kolla_ansible.__file__.replace('__init__.py',''))")etc/kolla/passwords.yml /etc/kolla/
```

## 성공 판정 기준

| 수준 | 기준 |
| --- | --- |
| Full success | 모든 노드에 SSH 키 배포 완료, Deploy host에서 전 노드로 passwordless SSH 성공 |
| Partial success | 일부 노드 네트워크 설정(NIC 이름 등)이 예상과 다름 |
| Valid failure | 리소스 부족으로 계획한 노드 수를 다 못 띄움 (Controller 1~2대로 축소해서 학습은 가능) |
| Invalid result | VM 생성 자체가 실패 |

## 관련 문서

- [Kolla-Ansible이란](what-is-kolla-ansible.md)
- [배포 절차](deploy-walkthrough.md)
