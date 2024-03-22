# 겹치는 시간 TOP10 계산 프로세스 분리 과정

[MOIZA 서비스](https://github.com/llBackend7/MOIZA)의 기능과 역할이 너무 많아졌습니다.

로그인, 알림 발송, 스케줄링, 계산 기능, 길 찾기 등 많은 일을 하고 있습니다.

그중 요청 스레드를 오래 붙잡는 것이 겹치는 TOP10을 계산하는 기능이어서 그 부분을 [MOIZA-TIME-CALCULATOR](https://github.com/iyk2h/MOIZA-TIME-CALCULATOR/tree/main)로 분리했습니다.

<img width="238" alt="image" src="https://github.com/iyk2h/MOIZA-TIME-CALCULATOR/assets/17765939/5b48f508-d7b5-4814-a46b-bdc7a6f7301d">

### 기존 

<img width="691" alt="image" src="https://github.com/iyk2h/MOIZA-TIME-CALCULATOR/assets/17765939/1adef236-739b-4f84-bad6-342f8ff5928a">

## 1차 개선

<img width="743" alt="image" src="https://github.com/iyk2h/MOIZA-TIME-CALCULATOR/assets/17765939/8e72dff6-b653-42e2-8756-0a7eda5ddcba">

시간을 계산하는 로직만 담당하는 부분을 따로 두어 client(Front)에서 직접 TIME-CALCULATOR 서버(이하 계산 서버)에게 요청했습니다.

### 새로운 시간 추가

<img width="702" alt="image" src="https://github.com/iyk2h/MOIZA-TIME-CALCULATOR/assets/17765939/bd369c51-396c-4957-bab3-518966faf520">

### Top10 조회 Moiza 서버에서 계산 서버에게 요청

<img width="703" alt="image" src="https://github.com/iyk2h/MOIZA-TIME-CALCULATOR/assets/17765939/ad463492-9e95-46d9-ba36-a9be3157b1e4">

여기서 계산서버는 계산만 하게 하는 게 좋을 것 같다는 의견이 나왔습니다. 추가로, 기존 계산 서버에서 시간 입력하는 기능도 있어 방 참여에 관여하게 되버리는 문제가 있습니다.

계산 서버에 계산된 값을 캐싱하고 캐싱된 값을 가져옵니다. 기존 계산 서버에 시간 입력을 둔 이유는 새로운 값이 입력되면 캐시를 초기화하기 위해서입니다.

## 2차 개선

<img width="720" alt="image" src="https://github.com/iyk2h/MOIZA-TIME-CALCULATOR/assets/17765939/134f0847-12c7-48fb-984a-4a57b8b782e1">

그래서, Moiza 서버에 새로운 값이 입력되면 계산 서버에게 캐시 초기화를 api호출합니다.

### 새로운 시간 추가

Moiza 서버에서 계산 서버에게 캐시를 초기화하는 api호출(8090/refresh-cache/{roomId})로 캐시 초기화

<img width="700" alt="image" src="https://github.com/iyk2h/MOIZA-TIME-CALCULATOR/assets/17765939/f106d9ef-03a0-4e1f-aa0f-d71d190dd8a4">

### Top10 조회 Moiza 서버에서 계산 서버에게 요청

<img width="703" alt="image" src="https://github.com/iyk2h/MOIZA-TIME-CALCULATOR/assets/17765939/9c1a9cc8-5681-44ca-adf6-e44ea5acbb2a">

---

## 최종 개선 프로세스 통합

## TIME-CALCULATOR 서버(계산 서버)대신 DateTimeToMembersService로

<img width="691" alt="image" src="https://github.com/iyk2h/MOIZA-TIME-CALCULATOR/assets/17765939/1adef236-739b-4f84-bad6-342f8ff5928a">

### 바뀐점

기존,   

입력된 시간을 가져와서 가능 시간 전체 조회해서 TOP10 계산


현재,

사용자가 시간을 입력하는 시점에서 LocalDateTime을 키로 하고 Member를 원소로 갖는 ConcurrentHashMap를 사용하여 각 시간대별 회원 정보를 관리.(DateTimeToMembers)

모임(Room)에 해당하는 DateTimeToMembers 객체를 가져오고, 해당 객체의 엔트리들을 회원 수에 따라 정렬한 뒤, 상위 10개를 반환

[코드 및 설명 보기](https://github.com/iyk2h/MOIZA-TIME-CALCULATOR/edit/main/README.md#%EB%AA%A8%EC%9E%84-%EC%B0%B8%EC%97%AC%EC%9E%90-%EA%B0%84-%EA%B2%B9%EC%B9%98%EB%8A%94-%EC%8B%9C%EA%B0%84%EB%8C%80-%EC%8B%9D%EB%B3%84)

### 데이터 흐름 예시
Room1에 user1, user2 및 user3이 서로 다른 회의 시간으로 예약되어 있는 예제 시나리오에 대해 dateTimeToMembers 및 dateTimeToMembersStorage에 저장된 데이터를 표시하는 테이블.

dateTimeToMembers 데이터

| Local Date Time         | Members          |
|-------------------------|------------------|
| 2023-07-30 10:00:00     | user1            |
| 2023-07-30 14:30:00     | user2, user3     |
| 2023-07-31 09:00:00     | user1, user2     |
| 2023-07-31 15:00:00     | user3            |
| ...                     | ...              |


이 표에서 각 행은 특정 'LocalDateTime' 및 해당 시간에 모임이 가능한 '모임원'을 나타냅니다.
예를 들어 2023-07-30 10:00:00에 user1은 모임 참석이 가능합니다.
'2023-07-30' 같은 날짜 '14:30:00'에 'user2'와 'user3' 모두 모임 참석이 가능합니다.
마찬가지로 2023-07-31 09:00:00에는 user1과 user2가 모임이 예정되어 있고 15:00:00에는 user3이 모임이 예정되어 있습니다.


dateTimeToMembersStorage 데이터

| Room Id       | DateTimeToMembers       |
|---------------|-------------------------|
| Room1         | (Data from Table 1)     |
| Room2         | (Data for Room2, if any)|
| ...           | ...                     |


이 표에서 각 행은 특정 'RoomId(모임)'와 해당 방의 'DateTimeToMembers'에 저장된 해당 데이터를 나타냅니다.
예를 들어 Room1의 경우 DateTimeToMembers에 저장된 데이터는 표 1과 동일합니다.


회원과의 정렬된 회의 시간(상위 10개)

| Rank | Local Date Time         | Members          |
|------|-------------------------|------------------|
| 1    | 2023-07-30 14:30:00     | user2, user3     |
| 2    | 2023-07-31 09:00:00     | user1, user2     |
| 3    | 2023-07-30 10:00:00     | user1            |
| 4    | 2023-07-31 15:00:00     | user3            |
| ...  | ...                     | ...              |


이 표에서 모임 시간은 각 시간에 예정된 모임원 수를 기준으로 내림차순으로 정렬됩니다. 만약, 모임원 수가 같다면 Local Date Time 오름차순
'Rank' 열은 정렬된 목록에서 모임 시간의 순위를 ​​나타냅니다.
'Local Date Time' 열은 각 모임의 특정 날짜와 시간을 보여줍니다.
'모임원' 열에는 해당 모임 시간에 예약된 사용자의 이름이 표시됩니다.

표의 실제 데이터는 각 모임 시간에 예정된 회원 수와 애플리케이션의 특정 구현에 따라 다를 수 있습니다. 위의 표는 더 나은 이해를 위해 가상의 예를 제공합니다.