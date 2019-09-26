## 이슈사항
* 쇼핑몰도 공식적으로 웹 접근성을 보장해야 한다는 사회적 이슈가 제기되고 있음
* 장애에 구애 없이 누구나 쉽게 이용할 수 있도록 정보 접근성 확보 필요

## 목표
* 웹 서비스 품질 향상
* 클레임 예방

## 개선 방안
* 인증/컨설팅 기관의 진단을 통해 체계적인 현 상황 분석 및 문제점 파악
* 지속적인 관리를 위한 자체 접근성 검증 기준안(가이드) 마련
* 성능 개선 과제 및 개선 방안 도출
* 웹 접근성 개선 진행
* 웹 접근성 검증 테스트 

## 진단 결과
* 유형수 : 43
    * 준수율: 55.6%
    * 준수 항목: 총 18개의 검사 항목 중 10개 항목 준수

* 진단 결과 일부 
<img src="http://dc2348.github.io/images/portfolio/ns/portfolio_ns_3_1.png">
<img src="http://dc2348.github.io/images/portfolio/ns/portfolio_ns_3_2.png">

## 자체 검증 기준안(가이드) 마련
* 평가 도구 : OpenWAX
* 평가 기준 : 웹 접근성 평가 90점 이상
* 평가 항목 : 주요 페이지 OpenWAX 실행하여 검증
    * 적절한 대체 텍스트
    * 키보드 포커스
    * 프레임 제목
    * 링크 텍스트
    * 기본 언어
    * 의도하지 않은 실행
    * 레이블 제공
* 평가 범위
    * 공통 요소 (Header, Footer, Side Navigation Bar, Navigation Bar)
    * 로그인
    * 메인
    * 장바구니
    * 해피딜
    * 상품상세
    * 주문서

## 성능개선 과제 및 개선 방안 도출
* 접근성 지침의 18개 검사 항목 중 상위 3개 항목에 대해 1차 개선 진행
* 웹 접근성에 대한 표준 기술 규격 WAI-ARIA를 사용

## 웹 접근성 개선 진행
* 개선 내용 일부

| 영역 | 항목 | 상세 | 참고 이미지 |
|--|--|--|--|
| 0. 애플리케이션 공통 | 대체텍스트 | header 아이콘 대체텍스트 삽입<br>1. 뒤로가기<br>2. 사이드메뉴<br>3. 검색<br>4. 장바구니<br>5. 편성표<br>6. nsmall 아이콘 | <img src="http://dc2348.github.io/images/portfolio/ns/portfolio_ns_3_3.png"><br><img src="http://dc2348.github.io/images/portfolio/ns/portfolio_ns_3_4.png"> |
|  | 대체텍스트 | GNB 바의 ⓝ아이콘 대체텍스트('신규 카테고리') 삽입<br>(스크린리더에서 정상적으로 인식함 확인) | <img src="http://dc2348.github.io/images/portfolio/ns/portfolio_ns_3_5.png"> |
|  | role | GNB 메뉴를 탭('tab')으로 인식 가능하도록 구현 | <img src="http://dc2348.github.io/images/portfolio/ns/portfolio_ns_3_6.png"> |
|  | 선택됨/미선택됨 | 선택 된 GNB 메뉴를 인식 가능하도록 구현 | <img src="http://dc2348.github.io/images/portfolio/ns/portfolio_ns_3_7.png"> |
|  | 초점 이동 | GNB 양옆의 그라데이션 영역은 초점이동 시 접근이 되지 않도록 처리 | <img src="http://dc2348.github.io/images/portfolio/ns/portfolio_ns_3_8.png"> |
|  | 펼침/접힘 | 더보기 버튼이 '접음' 상태인지 '펼침' 상태인지 인식 가능하도록 구현 | <img src="http://dc2348.github.io/images/portfolio/ns/portfolio_ns_3_9.png"> |
|  | 기본언어표시 | 기본 언어가 한국어('ko')로 설정됨 확인 | <img src="http://dc2348.github.io/images/portfolio/ns/portfolio_ns_3_10.png"> |
| 33. 오늘의 테마 | 대체텍스트 | 상품 이미지에 대한 대체텍스트를 이미지로 전달되는 상품정보와 동등한 수준으로 수정<br>기획전 이미지(고지형, 링크형)에 대한 대체텍스트가 이미지를 전달되는 기획전 정보와 동등한 수준으로 수정<br>(단, 기획전 텍스트가 없을 경우 단순히 '기획전'으로 노출 시킴) | <img src="http://dc2348.github.io/images/portfolio/ns/portfolio_ns_3_11.png"> |

## 웹접근성 검증 테스트
| 수정전 | 수정후 |
|--|--|
| <img src="http://dc2348.github.io/images/portfolio/ns/portfolio_ns_3_12.png"> | <img src="http://dc2348.github.io/images/portfolio/ns/portfolio_ns_3_13.png"> |
