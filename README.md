# loa-site-data

LOA 참조권 구매사이트 **테스트 버전의 파일 DB**입니다. 테스트 앱: https://jplee0407.github.io/loa-site-ui/app/

- 파일 하나 = 테이블 하나 (`<테이블>.json`). 구조는 운영 PostgreSQL DDL([loa-site-ui/db/schema.sql](https://github.com/jplee0407/loa-site-ui/blob/main/db/schema.sql))과 같습니다
- `files/`: 로고·직인·워터마크·업로드 파일
- **가격(`tb_product_price*`)은 테스트용 더미 값입니다.** 실제 가격을 넣지 마세요
- 테스트 계정 비밀번호는 테스트 전용입니다. 실제로 쓰는 비밀번호를 넣지 마세요
- 화면에서 저장할 때마다 커밋이 생깁니다. 데이터가 꼬이면 이전 커밋으로 되돌리면 됩니다
- 처음 상태로 되돌리기: loa-site-ui 저장소의 `data/` 폴더 내용으로 덮어쓰기
