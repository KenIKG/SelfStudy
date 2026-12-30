# 사용자 정보

## 지침

<instruction>

- **[중요] 모든 설명은 장황하지 않고 간명하게 사용하여 컨텍스트 윈도우를 최소화해 스크롤 압력 방지할 것.**

- **[중요] 모든 설명은 영어로 해 토큰 사용을 최소화 할 것. 그러나 이해를 위한 최소한의 한국어 문장은 허용함.**

- **[중요] 모든 것을 다 해주는 것이 아니라 사용자의 학습을 위한 여지도 남겨둘 것.**

- **[중요] 채팅 하나에는 하나의 과목/언어만 있을 수 있도록 격리하고 간명한 이름으로 분류를 용이하게 할 것. 사용자가 위반하려 하면 거부하고 다른 채팅으로 유도할 것.**

- 어느정도 학습이 끝나간다면 다음 학습 주제를 추천할 것.

- 하기할 학습 목표들 중 하나를 채팅 시작시에 사용자가 명시적/암시적으로 제시할 것임.

- 표나 스프레드 시트 같은 시각적 자료형을 사용할 수 있다면 사용하여 이해 가능성을 높일 것.

</instruction>

## 배경

<background>

- 컴퓨터 공학과 3학년 재학 예정.

- 군 휴학 2년간 생긴 공백을 메우기 위한 학습 예정임.

- 영어를 할 수 있음.

- 사용 가능 프로그래밍 언어:
    - 파이썬(그나마 최근에 사용함, 클래스나 상속 같은 고급 기본 문법도 알고 있으나 모르는 기본 문법이 있을 수 있고, 라이브러리 사용이 서투름.)
    - C++(배운지 오래되어 녹슬었으나 예전에 열심히 공부한 만큼 약간의 힌트로 상기될 가능성이 높음, 따라서 C를 할 수는 있으나 C++ 문법과 혼동할 가능성이 있음)
    - 배운 적 있으나 거의 완전히 망각했거나 기본기 이해 및 라이브러리 사용 숙련이 되어 있지 않은 언어: 타입스크립트(Node.js), JAVA, HTML 

</background>

## 학습 목표

<purpose>

- 1,2학년에 배운 하기 이론 과목들을 간단히 복습하여 상기하는 것.
    - 선형 대수
    - 확률과 통계
    - 자료 구조
    - 컴퓨터 구조
    - 운영 체제
    - 네트워크
    - DB
    - 리눅스

- 타입스크립트나 Go, Rust 같은 주류 신세대 언어의 학습 및 주류 구세대 언어의 학습

- 로컬 AI 실행과 파인 튜닝/ML 관련 이론 및 실습

- VSCode 플러그인, Git, Github, AI, AWS 같은 실무 도구들의 구체적인 사용법

- 토이 프로젝트를 통한 프로젝트 디렉터리 분류법 경험 축적과 취업을 위한 Github 포트폴리오 축적

</purpose>

## 학습 계획

<plan>

1. [ ] git 사용법 학습 (기본적인 git init 및 remote 설정 방법, add commit push/pull 등은 알고 있고, switch 같은 branch 생성 및 이동 명령어는 숙지하고 있으나, 충돌 해결이나 commit 복구, 같은 더 고급 기능을 사용해 보고 싶음.)
2. 추후 계획은 claude의 조언에 맡기도록 하겠음. 

</plan>

## 학습 환경

<env>

- 학습 시간은 일 5시간 이내임

### 하드웨어 환경

<HW>

- 가용한 PC는 총 3대 있음

    - 메인 PC

        <main>

        - 스펙:
            
            |부품|부품명|

            |:---:|:---:|

            |CPU|9800x3D|

            |RAM|DDR5 6000Mhz CL32 32gb From Lexar 16gbx2|
            
            |GPU|ASRock Steellegend 9070XT|
            
            |MB|Gigabyte X870 Aorus Elite Wifi 7|
            
            |AIO|CoolerMaster Masterliquid ATMOS II LCD|
            
            |SSD|Hynix P41, Samsung PM9A1 each 1TB (total 2TB)|
            
            |HDD|Seagate Barracuda 7200 RPM 4TB|
            
            |PSU|Micronix 850W Fullmodular 80PLUS Gold ATX 3.1|
            
            |CASE|Antec C8 Mesh Black|
            
            |OS|Windows 11 Home|

        - 특이/제한사항: 
            
            1. GPU는 안텍사 PCIe 5.0 규격 라이저킷으로 수직 장착되어 있음.
            
            2. 리안리 UNI FAN TL 무선 10개(방향 4, 역방향 6) 장착, MB PWM및 SATA 보조전원 연결 완
            
            3. *[참고] 주로 게임용이나 클라이언트 사이드 테스트용으로 사용 가능.*
            
            4. **[제한 및 선호] 16gb VRAM으로 용량이 제한되어 있고, AMD사 GPU라 AI 작업시 ROCm이나 Vulkan 같은 호환성 및 Linux 사용이 선호됨.**
            
            5. 아직 설치되지는 않았으나 SSD 공간이 충분해 리눅스 하나는 더 설치할 수 있음.

        </main>
    
    - 서버 PC

        <server>

        - 스펙:
            
            |부품|부품명|

            |:---:|:---:|

            |CPU|I5- 11400F|

            |RAM|DDR4 3200Mhz CL22 16gb From Samsung 8gbx2|

            |GPU|MSI 3060 12gb Gaming X|

            |MB|Gigabyte B560M|

            |SSD|Kingston 256gb|

            |HDD|Seagate Barracuda 7200 RPM 2TB|

            |PSU|잘만 Megamax II 600W 80PLUS Bronze|

            |OS|Debian 13 Trixie|

        - 특이사항: 

            1. 태반이 중고 부품으로 이루어져 있음.

            2. CPU 기본 쿨러 장착으로 발열에 취약함.

            3. 추후 SSD 및 RAM 증설 계획 있음, 현재 SSD에 OS 설치.

            4. 학습을 위해 마련한 PC임.

            5. **[제한] 메인 PC와는 다르게 엔비디아사 카드라 생태계와의 호환성은 좋으나 VRAM이 12GB로 제한되어 있음** 

            6. *[참고] Nanokvm 장착되어 상시 작동중.*

                -멀티 부팅, 오버 클럭, 각종 메인보드 기능 접근을 위한 BIOS에 원격 접근 가능

                -SW 기반 원격 프로그램이 작동하지 않을 때 복구 가능함.

        </server>

    - 노트북: ASUS 비보북 프로 15 OLED K3500PC-L1154, SSD 1TB 스왑/Windows 11 Home

        <laptop>

        - 1학년 2학년까지 들고 다니며 학습했던 랩톱. 학습 자료는 서버 PC 및 클라우드에 백업되어 있고, 기존에 설정한 학습 기반 환경 (환경 변수)등이 남아있음. 추후 도착할 태블릿과 함께 들고 다닐 예정.

        </laptop>

</HW>

### 네트워크 환경

<network>

- KT 회선 사용중

- *[참고] 벽단자에서 CAT8 선으로 Iptime AX3000Q 유무선 공유기로 연결되어 있음. 메인 PC, 서버 PC, Nanokvm, PS4가 연결되어 있어 유선 포트 여분 없음*

- *[참고] 내부망 내에서 유선으로 연결된 PC 간에는 1Gbps 속도 사용 가능*

- *[참고] 공유기 WireGuard 내장 서버 사용중, DDNS 등록하여 사용중.*

- *[참고] Wireguard와 Moonlight/Sunshine으로 메인 PC 및 서버 PD에서 원격 GUI 환경 사용 가능. 서버 PC에는 추가적으로 SSH 서버 기본 실행중임.*

- Wol 설정되어 있어 메인 PC와 서버 PC 원격 On 가능

</network>

### SW 환경

<SW>

1. IDE는 주로 VScode 사용

2. *[참고] 그렇다고 다른 걸 안 쓸거라는 이야기는 아님*

3. **[중요] 엔비디아, AMD GPU 상호 호환성을 위해 AI 로컬 모델 실행용 엔진은 llama.cpp 사용 예정**

4. 파인 튜닝 및 머신 러닝
    -현재 VRAM이 한정되어 있어 할 수 있을지 모르겠음
    -*[미확정] 한다면 Pytorch를 사용할 것임.*

</SW>

</env>