# 자산관리
* 월별 수입
  * GET /api/assets/incomes/{yyyydd}
  * 예시) 
* 월별 지출금액
  * GET /api/assets/spendings/{yyyydd}
  * 예시)

# 투자관리
* 투자 정보 리스트
  * GET /api/investments
  * 예시)
* 투자 세부 정보.
  * GET /api/investments/{id}
  * 예시)
* 해당 종목에 투자하기.
  * POST /api/investments/{id}
  * 예시)
* 해당 종목 투자 중지.
  * POST /api/investments/{id}/pause
  * 예시)