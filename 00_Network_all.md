🧠 실무 유용한 네트워크 명령어 모음

명령어 | 사용 시기 | 설명 및 실무 예제
-- | -- | --
ip a | IP 주소/인터페이스 확인 시 | ip a로 현재 네트워크 인터페이스와 IP 주소 확인
ip r | 라우팅 테이블 확인 시 | ip r로 기본 게이트웨이, 라우팅 경로 확인
ping | 네트워크 연결 확인/지연 확인 시 | ping 8.8.8.8 (Google DNS로 인터넷 연결 확인)
traceroute | 경로 추적 시 | traceroute google.com (중간 라우터 확인)
curl | HTTP 요청 테스트 시 | curl -I http://localhost (헤더만 가져오기)
wget | 원격 파일 다운로드 시 | wget http://example.com/file.txt
netstat | 포트 열림 상태/연결 확인 시 | netstat -tulnp (리슨 중인 포트 확인)
ss | netstat 대체 도구 | ss -tuln (TCP/UDP 리슨 포트 확인)
nc (netcat) | 포트 오픈/리슨 테스트 시 | nc -l 8080 (8080 포트에서 대기)
telnet | 포트 접근 가능 여부 확인 시 | telnet 192.168.0.10 22 (SSH 포트 접근 확인)
dig | DNS 정보 확인 시 | dig google.com (도메인 IP 확인)
nslookup | 도메인 -> IP 변환 확인 시 | nslookup example.com
nmap | 포트 스캔/보안 점검 시 | nmap -sS 192.168.0.1 (TCP 스캔)
tcpdump | 패킷 캡처/문제 분석 시 | tcpdump -i eth0 port 80 (HTTP 트래픽 캡처)
ethtool | NIC 상태 확인 시 | ethtool eth0 (링크 상태, 속도 확인)
hostname -I | 현재 IP 주소 간단 확인 시 | hostname -I
arp | ARP 테이블 확인 시 | arp -n
ip neigh | 네트워크 이웃 정보 확인 시 | ip neigh (ARP 캐시와 유사)
iftop | 실시간 네트워크 트래픽 모니터링 시 | sudo iftop -i eth0
nload | 네트워크 대역폭 사용량 실시간 보기 시 | nload (인터페이스 선택 가능)

# Linux 네트워크 실무 명령어 가이드

## 1. 네트워크 기본 정보 확인

### 1.1 IP 주소 및 인터페이스 확인
**명령어**: `ip a` (또는 `ip addr show`)

```bash
# 전체 인터페이스 정보 확인
ip a

# 특정 인터페이스만 확인
ip a show eth0
```

**실무 사용 예시**:
- 서버 배포 후 IP 설정 확인
- 네트워크 문제 발생 시 인터페이스 상태 점검
- 가상머신이나 컨테이너의 네트워크 설정 확인

### 1.2 간단한 IP 주소 확인
**명령어**: `hostname -I`

```bash
# 현재 시스템의 IP 주소만 간단히 확인
hostname -I
```

**실무 사용 예시**:
- 스크립트에서 현재 서버 IP를 변수로 활용
- 로그 파일에 서버 IP 기록

### 1.3 라우팅 테이블 확인
**명령어**: `ip r` (또는 `ip route show`)

```bash
# 라우팅 테이블 전체 확인
ip r

# 특정 목적지에 대한 라우팅 경로 확인
ip route get 8.8.8.8
```

**실무 사용 예시**:
- 네트워크 통신 안 될 때 게이트웨이 설정 확인
- 다중 네트워크 환경에서 라우팅 경로 점검
- VPN 연결 후 라우팅 테이블 변경 사항 확인

## 2. 네트워크 연결 테스트

### 2.1 기본 연결 확인
**명령어**: `ping`

```bash
# 기본 연결 확인 (무한)
ping 8.8.8.8

# 횟수 제한하여 테스트
ping -c 4 google.com

# 대기 시간 조절 (1초 간격)
ping -i 1 -c 5 192.168.1.1
```

**실무 사용 예시**:
- 서버간 네트워크 연결성 확인
- 인터넷 연결 상태 점검
- 네트워크 지연시간(latency) 측정

### 2.2 경로 추적
**명령어**: `traceroute`

```bash
# 목적지까지의 경로 추적
traceroute google.com

# 수치로만 표시 (DNS 조회 안함)
traceroute -n 8.8.8.8
```

**실무 사용 예시**:
- 네트워크 지연이나 패킷 손실 구간 파악
- ISP나 네트워크 경로 문제 진단
- 해외 서버 접속 시 경유 지점 확인

### 2.3 포트 접근성 테스트
**명령어**: `telnet`

```bash
# 특정 포트 접근 가능 여부 확인
telnet 192.168.1.100 22

# 웹서버 포트 확인
telnet example.com 80
```

**실무 사용 예시**:
- 방화벽 설정 후 포트 개방 확인
- 서비스 포트가 정상적으로 리슨 중인지 확인
- 원격 서버의 특정 서비스 접근 가능성 테스트

## 3. HTTP/웹 서비스 테스트

### 3.1 HTTP 요청 테스트
**명령어**: `curl`

```bash
# 기본 GET 요청
curl http://example.com

# 헤더 정보만 확인
curl -I http://localhost:8080

# POST 데이터 전송
curl -X POST -d "key=value" http://api.example.com

# JSON 데이터 전송
curl -H "Content-Type: application/json" -d '{"name":"test"}' http://api.example.com

# 응답 시간 측정
curl -w "%{time_total}\n" -o /dev/null -s http://example.com
```

**실무 사용 예시**:
- API 서버 동작 확인
- 웹서비스 배포 후 정상 작동 테스트
- 로드밸런서 설정 후 백엔드 서버 응답 확인
- 헬스체크 엔드포인트 모니터링

### 3.2 파일 다운로드
**명령어**: `wget`

```bash
# 파일 다운로드
wget http://example.com/file.txt

# 백그라운드 다운로드
wget -b http://example.com/largefile.zip

# 재시도 옵션
wget --tries=3 http://example.com/file.txt
```

**실무 사용 예시**:
- 서버에서 외부 자원 다운로드
- 배포 스크립트에서 필요 파일 자동 다운로드
- 백업 파일 원격 저장소에서 복원

## 4. 포트 및 연결 상태 확인

### 4.1 포트 상태 확인 (전통적 방법)
**명령어**: `netstat`

```bash
# 리슨 중인 모든 포트 확인
netstat -tulnp

# TCP 연결만 확인
netstat -tnlp

# 특정 포트 확인
netstat -tulnp | grep :80
```

**실무 사용 예시**:
- 서비스 배포 후 포트 바인딩 확인
- 보안 점검 시 불필요한 오픈 포트 확인
- 프로세스별 네트워크 사용 현황 파악

### 4.2 포트 상태 확인 (현대적 방법)
**명령어**: `ss`

```bash
# 모든 리슨 포트 확인
ss -tuln

# 프로세스 정보 포함
ss -tulnp

# TCP 연결된 소켓만 확인
ss -t state established
```

**실무 사용 예시**:
- netstat보다 빠른 성능으로 대용량 서버 모니터링
- 연결 상태별 소켓 필터링
- 성능 분석 시 더 정확한 정보 제공

### 4.3 포트 테스트 도구
**명령어**: `nc` (netcat)

```bash
# 특정 포트에서 대기 (서버 모드)
nc -l 8080

# 포트 접근 테스트 (클라이언트 모드)
nc -zv 192.168.1.100 22

# 포트 범위 스캔
nc -zv 192.168.1.100 20-25
```

**실무 사용 예시**:
- 간단한 TCP/UDP 서버 테스트
- 방화벽 규칙 테스트
- 네트워크 연결성 스크립트 작성

## 5. DNS 관련 작업

### 5.1 DNS 조회 (상세)
**명령어**: `dig`

```bash
# 기본 A 레코드 조회
dig google.com

# 특정 DNS 서버 사용
dig @8.8.8.8 google.com

# MX 레코드 조회
dig google.com MX

# 역방향 DNS 조회
dig -x 8.8.8.8

# 간단한 결과만 출력
dig +short google.com
```

**실무 사용 예시**:
- 도메인 설정 후 DNS 전파 확인
- 메일 서버 설정 시 MX 레코드 확인
- DNS 서버 변경 후 조회 테스트
- 로드밸런싱 설정 확인

### 5.2 DNS 조회 (간단)
**명령어**: `nslookup`

```bash
# 기본 조회
nslookup google.com

# 특정 DNS 서버 사용
nslookup google.com 8.8.8.8

# 대화형 모드
nslookup
```

**실무 사용 예시**:
- 빠른 도메인-IP 변환 확인
- DNS 서버 응답 테스트
- 간단한 DNS 문제 진단

## 6. 네트워크 보안 및 스캐닝

### 6.1 포트 스캐닝
**명령어**: `nmap`

```bash
# 기본 TCP 스캔
nmap 192.168.1.1

# 특정 포트 스캔
nmap -p 22,80,443 192.168.1.1

# 서비스 버전 확인
nmap -sV 192.168.1.1

# 네트워크 전체 스캔
nmap 192.168.1.0/24

# 스텔스 스캔
nmap -sS 192.168.1.1
```

**실무 사용 예시**:
- 보안 점검 시 오픈 포트 확인
- 네트워크 자산 발견
- 방화벽 설정 검증
- 서비스 배포 후 포트 확인

## 7. 네트워크 인터페이스 관리

### 7.1 NIC 상태 확인
**명령어**: `ethtool`

```bash
# 인터페이스 상태 확인
ethtool eth0

# 링크 속도와 듀플렉스 확인
ethtool eth0 | grep -E "(Speed|Duplex|Link)"

# 통계 정보 확인
ethtool -S eth0
```

**실무 사용 예시**:
- 네트워크 성능 문제 진단
- 케이블 연결 상태 확인
- NIC 하드웨어 문제 파악

## 8. ARP 및 네트워크 이웃 정보

### 8.1 ARP 테이블 확인
**명령어**: `arp`

```bash
# ARP 테이블 전체 확인
arp -a

# 수치로만 표시
arp -n

# 특정 IP의 MAC 주소 확인
arp 192.168.1.1
```

### 8.2 네트워크 이웃 정보 (현대적 방법)
**명령어**: `ip neigh`

```bash
# 네트워크 이웃 정보 확인
ip neigh

# ARP 캐시 갱신
ip neigh flush all
```

**실무 사용 예시**:
- MAC 주소 기반 장비 식별
- 네트워크 보안 점검
- DHCP 할당 현황 파악

## 9. 실시간 네트워크 모니터링

### 9.1 패킷 캡처 및 분석
**명령어**: `tcpdump`

```bash
# 특정 인터페이스 패킷 캡처
tcpdump -i eth0

# 특정 포트 트래픽만 캡처
tcpdump -i eth0 port 80

# 호스트별 필터링
tcpdump -i eth0 host 192.168.1.100

# 파일로 저장
tcpdump -i eth0 -w capture.pcap

# HTTP 요청 내용 확인
tcpdump -i eth0 -A port 80
```

**실무 사용 예시**:
- 네트워크 문제 진단
- 보안 사고 분석
- 애플리케이션 통신 패턴 분석
- 성능 병목 지점 파악

### 9.2 실시간 트래픽 모니터링
**명령어**: `iftop`

```bash
# 기본 트래픽 모니터링
sudo iftop

# 특정 인터페이스 모니터링
sudo iftop -i eth0

# 포트 정보 표시
sudo iftop -P
```

### 9.3 대역폭 사용량 모니터링
**명령어**: `nload`

```bash
# 기본 모니터링
nload

# 특정 인터페이스 모니터링
nload eth0

# 여러 인터페이스 동시 모니터링
nload eth0 eth1
```

**실무 사용 예시**:
- 서버 대역폭 사용량 실시간 확인
- 네트워크 성능 모니터링
- DDoS 공격이나 이상 트래픽 감지

## 10. 실무 시나리오별 명령어 조합

### 10.1 웹서버 문제 진단
```bash
# 1. 서버 IP 및 인터페이스 확인
ip a

# 2. 웹서버 포트 리슨 상태 확인
ss -tulnp | grep :80

# 3. 외부에서 접근 가능한지 확인
curl -I http://서버IP

# 4. 방화벽이나 네트워크 문제인지 확인
telnet 서버IP 80
```

### 10.2 네트워크 연결 문제 진단
```bash
# 1. 기본 연결성 확인
ping 8.8.8.8

# 2. DNS 문제인지 확인
nslookup google.com

# 3. 라우팅 경로 확인
traceroute google.com

# 4. 게이트웨이 설정 확인
ip r
```

### 10.3 보안 점검
```bash
# 1. 오픈 포트 확인
nmap -sS localhost

# 2. 현재 연결 상태 확인
ss -tuln

# 3. 의심스러운 연결 확인
ss -t state established

# 4. ARP 스푸핑 확인
ip neigh
```

## 11. 유용한 팁과 옵션

### 11.1 자주 사용하는 별칭(alias) 설정
```bash
# ~/.bashrc 또는 ~/.bash_aliases에 추가
alias ports='ss -tulnp'
alias myip='hostname -I'
alias netcon='ss -t state established'
alias listening='ss -tulnp | grep LISTEN'
```

### 11.2 원라이너 스크립트
```bash
# 모든 인터페이스의 IP 주소만 추출
ip a | grep 'inet ' | awk '{print $2}' | cut -d'/' -f1

# 리슨 중인 포트만 간단히 출력
ss -tulnp | grep LISTEN | awk '{print $5}' | cut -d':' -f2 | sort -n

# 현재 연결된 외부 IP 확인
ss -t state established | awk '{print $4}' | cut -d':' -f1 | sort | uniq
```

이 가이드의 명령어들을 조합하여 실무에서 발생하는 다양한 네트워크 문제를 효과적으로 진단하고 해결할 수 있습니다.
