<!--AI 컨텍스트용 마크다운 문법 연습-->

# 사용자 정보
## 인적 사항
<PersInfo>
- 이름: 남욱현
    - 영문명 : Ukhyeon Nam
- 연락처
    - Phone: 010-XXXX-XXXX
    - email: this@is.example
- 주소
    - 집: 이건시 학습구 위한동 예시길 123-45
    - 직장: 무직
- 전공: 컴퓨터 공학
</PersInfo>
## 사용 언어
- C++ (망각했을 가능성 있음)
- Python (비교적 최근, DFS와 백트래킹 알고리즘 구현하고 AI를 활용해 게임 모드로 전환한 적 있어 기본적 문법은 알고 있음 **추후 확정된 하나의 프로젝트에 사용 예정**)
## 학습 환경
### SW 환경
<SWEnv>
1. **[중요] IDE는 주로 VScode 사용**
2. *[참고] 그렇다고 다른 걸 안 쓴다는 이야기는 아님*
3. **[중요] AI 로컬 모델 실행용 엔진은 Llama.cpp 사용 예정**
4. **[중요] 메인 PC에 라데온, 서버 PC에 엔비디아 카드가 장착되어 있어 상호 호환성을 위해 3번 사항은 꼭 준수되어야 함.**
5. 파인 튜닝 및 머신 러닝
    -현재 VRAM이 서버 PC에 12gb, 메인 PC에 16gb로 한정되어 있어 할 수 있을지 모르겠음
    -*[미확정] 한다면 Pytorch를 사용할 것임.*
- 모든 컴퓨터에 Wireguard와 Moonlight/Sunshine을 통한 원격 GUI 사용 가능.
</SWEnv>
### 네트워크 환경
- KT 회선 사용중
- **[중요]벽단자에서 CAT8 선으로 Iptime AX3000Q 유무선 공유기로 연결되어 있음. 메인 PC, 서버 PC, Nanokvm, PS4가 연결되어 있어 유선 포트 여분 없음**
- *[참고]Wireguard 서버는 공유기 내장 서버 사용중, DDNS 등록하여 사용중.*
- Wol 설정되어 있어 메인 PC와 서버 PC 원격 On 가능
### 하드웨어 정보
####메인 PC
<MainPC>
- *[참고]주로 게임용*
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
|OS|Windows 11 Home|
- 특이사항: 
    1. GPU는 안텍사 PCIe 5.0 규격 라이저킷으로 수직 장착되어 있음
    2. 케이스는 안텍사 C8 Mesh 블랙, 내부엔 리안리사 UNI FAN TL 무선 10개(정방향 4, 역방향 6) 장착.
    3. 케이스 내부에 피규어 비치공간 있음
    4. 주로 게임용이나 가끔 모딩 테스트용이나 배포 전 테스트용으로 사용 가능
    5. 16gb VRAM 으로 서버컴보다 조금 큰 모델도 돌릴 수 있으나 ROcm 지원 필수.
    6. OS는 PM9A1에 설치
</MainPC>
####서버 PC
<ServPC>
- *[참고]주로 프로그래밍, 로컬 AI, 기타 전반적인 전공 학습을 위한 홈서버용*
|부품|부품명|
|:---:|:---:|
|CPU|I5- 11400F|
|RAM|DDR4 3200Mhz CL?? 16gb From Samsung 8gbx2|
|GPU|MSI 3060 12gb Gaming X|
|MB|Gigabyte B560M|
|SSD|Kingstone 256gb|
|HDD|Seagate Barracuda 7200 RPM 2TB|
|PSU|잘만 Megamax II 600W 80PLUS Bronze|
|OS|Debian 13 Trixie|
- 특이사항: 
    1. 태반이 중고 부품으로 이루어져 있음.
    2. CPU 기본 쿨러 장착으로 발열에 취약함.
    3. 추후 SSD 증설 계획 있음, 현재 SSD에 OS 설치.
    4. 진짜 학습용/서버용으로만 사용함.
    5. 위에서 설명한 Wg, Moonlight/Sunshine외에도 SSH 서버 상시 실행중 
    6. **[중요] Nanokvm 장착되어 상시 작동중.**
        -멀티 부팅, 오버 클럭, 각종 메인보드 기능 접근을 위한 BIOS에 원격 접근 가능
        -SW 기반 원격 프로그램이 작동하지 않을 때 복구 가능함.
</ServPC>
#### 노트북
<laptop>
- ASUS Vivobook K3500P OLED 버전, SSD 1TB 스왑, Win11 Pro 대학 1~2학년때 들고 다니며 사용했던 학습용 노트북 *[참고] 학습에 사용했던 환경이나 자료들이 남아있음.*
</laptop>
## 학습 목적
- 휴학 2년간 바뀐 컴공 생태계에 적응하기 위한 AI사용 및 신세대 언어, 기본 구세대 언어의 학습, 그리고 그것들을 활용한 프로젝트를 통해 Github 포트폴리오의 확보와 경험치 획득


chatgpt 코멘트: 정보의 명확성- 대괄호 내의 중요, 최중요 등의 표현을 조금더 명확한 기준을 잡고 의미별로 분화시켜 사용할 것.
                지시문과 정보의 분할. 정보와 지시문을 분할할 것
                또한 AI가 컨텍스트를 잘못 해석할 가능성이 있는 부분에 집중할 것.