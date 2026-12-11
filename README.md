# 고급 모바일 프로그래밍 실습

고급 모바일 프로그래밍 주차별 실습 코드를 모은 저장소입니다. 주차마다 Kotlin으로 만든 안드로이드 스튜디오 프로젝트가 하나씩 들어 있습니다.

- 기간: 2023.09 ~ 2023.10
- 계기: 고급 모바일 프로그래밍 실습 (주차별)
- 기술: Kotlin, Android(compileSdk 33, minSdk 24), MotionLayout, ViewModel·LiveData, Room, Retrofit·Moshi, WorkManager, RecyclerView

## 구성

| 경로 | 내용 |
| --- | --- |
| `week2/MyApplication/` | 커스텀 뷰. 화면을 누른 자리에 사각형이나 원을 그립니다(라디오 버튼으로 모양 선택). |
| `week3/` | 알림. 알림 권한을 요청하고 알림 채널을 만든 뒤, 버튼을 누르면 알림을 띄웁니다. |
| `week4/` | 애니메이션. MotionLayout으로 학생·교직원 입력 화면을 바꾸고, ViewModel로 입력값을 유지합니다. |
| `week5/` | Room. 학생·수업·수강 테이블(외래 키, 1:N 관계)을 만들고 학생 추가·삭제·조회, 수강 등록을 합니다. |
| `week6/` | Retrofit으로 GitHub API에서 사용자의 저장소 목록을 받아 Room에 저장하고, WorkManager로 15분마다 갱신합니다. |
| `week7/` | week6를 Retrofit·DB·Repository·ViewModel 파일로 나눈 버전. WorkManager 작업 상태를 관찰하는 코드가 더해졌습니다. |

## 실행 방법

1. 안드로이드 스튜디오에서 주차 폴더를 프로젝트로 엽니다. week2만 `week2/MyApplication/`을 엽니다.
2. Gradle 동기화 후 에뮬레이터나 기기에서 실행합니다. 각 폴더에 Gradle Wrapper(7.5)가 들어 있습니다.

week6·week7은 GitHub 사용자 이름을 입력하고 `Start Worker` 버튼을 누르면 목록을 받아옵니다. 이 작업은 데이터 요금이 붙지 않는 네트워크(Wi-Fi 등)에 연결되어 있고 배터리가 부족하지 않을 때만 실행됩니다.
