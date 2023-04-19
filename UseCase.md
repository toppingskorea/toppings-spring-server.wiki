## Toppings UseCase

### ✅ User

- 서비스 이용을 위해 회원가입과 카카오 로그인을 제공한다.
- 회원가입 시 추가정보로 국적을 선택할 수 있다. (필수, 중복 선택 불가능)
- 회원가입 시 추가정보로 식습관을 선택할 수 있다. (중복 선택 가능)

### ✅ Restaurant

- 음식점을 등록/수정/삭제/조회할 수 있다.
- 음식점 조회 시 별점과 리뷰 갯수 정보도 함께 필요하다.
- 음식점의 이름, 카테고리, 주소, 좌표, 사진 정보를 등록한다. (전부 필수)

- 음식점을 검색/필터링할 수 있다.
  - Reviewer's Characteristic과 Food Category 두가지로 필터링할 수 있다.
  - Reviewer's Characteristic는 Eating Habit과 Nationality 두가지로 구분된다.
  - Eating Habit과 Nationality는 검색 시 서로 중복 선택이 가능하다.
  - Eating Habit은 Nationality는 검색 시 각각 중복 선택이 가능하다.
  - Reviewer's Characteristic과 Food Category는 서로 중복되어 선택할 수 없다.
  - 필터링에 따라 평균, 리뷰 갯수도 변경된다.

- 음식점 목록 조회 정렬 기준
  - Most Reviewed(리뷰가 많은 순) > Most Recent(최신 리뷰가 등록된 순) > Most Rated(평점이 높은 순)
  - 필터링 조건이 존재하면 필터링된 음식점 리스트를 기준으로 정렬해야 한다.

- 등록된 음식점들은 카카오 맵에 표시되어야 한다.
  - 1개 이상의 리뷰가 작성된 음식점만 지도에 표시된다.
 

### ✅ Review

- 리뷰를 등록/수정/삭제/조회할 수 있다.
- 승인된 리뷰만 보여진다.
- 리뷰는 사진, 별점(필수), 내용(필수)
- 리뷰 조회 시 사진, 작성자 이름, 평점, 작성일, 작성자 국적, 작성자 식습관, 리뷰 내용이 필요하다.

### ✅ Top-Pick


### ✅ RecentSearch

- 최근 검색한 식당 정보를 조회/삭제할 수 있다.

### ✅ Notification

- 거절된 리뷰는 거절 사유와 함께 작성자에게 알림이 가야한다.



