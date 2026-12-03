# 꾸준함의 힘

처음 만든 CPU 스케줄러는 프로세스의 실행 순서를 계산했습니다. 한 버전씩 다듬어, 여섯 번째 버전에서는 같은 입력으로 두 스케줄링 구현의 속도까지 비교합니다. [첫 버전](https://github.com/jdonghyeon462-cloud/cpu-scheduling-simulator-v1) · [여섯 번째 버전](https://github.com/jdonghyeon462-cloud/cpu-scheduling-simulator-v6)

<p align="center">
  <img src="./assets/neuer-goal.svg" width="100%" alt="Manuel Neuer’s Goal. Three saves repeat as FC Bayern Munich crest flags wave amid red flare smoke. Born 27 March 1986. At FC Bayern Munich since 2011. FIFA World Cup winner in 2014 and UEFA Champions League winner in 2013 and 2020." />
</p>

<picture>
  <source media="(max-width: 640px)" srcset="./assets/developer-profile-mobile.svg" />
  <img src="./assets/developer-profile.svg" width="100%" alt="ddongsta의 개발자 프로필. 관심 분야는 운영체제, 데이터베이스, 하드웨어입니다. Python, C, C++, Shell, Java를 배웠고 프런트엔드에서는 HTML, CSS, JavaScript를 사용했습니다." />
</picture>

## 프로젝트

C 팀 프로젝트에서는 연결 리스트와 스택을 다뤘습니다. CPU 스케줄러에서는 원형 큐와 최소 힙을 사용해 다음에 실행할 프로세스를 고르는 방법을 실험했습니다.

<a href="https://github.com/jdonghyeon462-cloud/cpu-scheduling-simulator-v6"><img src="./assets/project-scheduler.svg" width="100%" alt="CPU Scheduling Lab 저장소 열기" /></a>

같은 프로세스 목록을 FCFS, 비선점 SJF, 라운드 로빈으로 실행해 대기 시간을 비교합니다. 최소 힙을 도입한 뒤에는 기존 SJF 구현과 결과가 일치하는지, 실행 시간이 얼마나 달라지는지 벤치마크로 확인했습니다.

<a href="https://github.com/jdonghyeon462-cloud/cpu-scheduling-simulator-v6/tree/main/viewer"><img src="./assets/project-viewer.svg" width="100%" alt="Scheduling Trace Viewer 소스 열기" /></a>

스케줄러가 저장한 JSON 기록을 브라우저에서 재생하는 뷰어입니다. 타임라인을 따라가며 각 프로세스가 언제 기다리고 언제 CPU를 쓰는지 확인할 수 있습니다.
