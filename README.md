# 이호영 | 데이터 분석 프로젝트

기계 전공에 데이터 분석 경험을 더한 이호영입니다. Python과 SQL을 배운 뒤 팀 프로젝트에서 데이터를 정리하고, 분석에 쓸 기준을 비교하고, 결과를 발표했습니다.

## 서울의 기분 · 서울시 자치구 스트레스 분석

서울시 교통·환경·소음·안전 데이터를 활용해 자치구별 스트레스 유형을 분석하고, 유형에 맞는 장소를 탐색할 수 있도록 만든 팀 프로젝트입니다.

빅데이터캠퍼스에서 분석에 필요한 데이터를 선별하고 반출을 신청했습니다. MariaDB에 적재한 데이터를 1차로 정리하고, 소음 담당으로서 집계 기준과 가중치를 검토했습니다. 자치구 군집 분석과 장소 태그 검수도 맡았습니다.

| 코드 | 살펴볼 부분 |
| --- | --- |
| [소음 데이터 재검증](https://github.com/KyungminChang/8ssible-Healing-Seoul-Analysis/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20HY/%EC%86%8C%EC%9D%8C_%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%9E%AC%EA%B2%80%EC%A6%9D.ipynb) | 소음 점수의 보간 전후 비교와 자치구 순위 변화 확인 |
| [자치구 군집 분석](https://github.com/KyungminChang/8ssible-Healing-Seoul-Analysis/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20HY/%ED%81%B4%EB%9F%AC%EC%8A%A4%ED%84%B0%EB%A7%81.ipynb) | 결측 보정과 표준화, 군집 수별 분리도와 크기 균형 비교 |

## Olist · 배송 지연과 사전재고 운영 제안

브라질 전자상거래 주문 데이터로 배송 지연과 리뷰를 살펴보고 권역별 운영 개선안을 제안한 팀 프로젝트입니다.

주문·배송 데이터의 전처리와 물류 통계 분석을 맡았습니다. 주와 상품군별 수요를 살펴 어느 지역에 어떤 상품을 미리 배치할지 제안했습니다. 사전재고 효과는 조건을 두고 추정했습니다.

| 코드 | 살펴볼 부분 |
| --- | --- |
| [주문·배송 데이터 전처리](https://github.com/KyungminChang/team-oldest-olist-analysis/blob/main/notebooks/Distribution_hub/HY/%EC%A0%84%EC%B2%98%EB%A6%AC.ipynb) | 원천 테이블의 키·결측 확인, 배송 일자 정리, 분석용 데이터 생성 |
| [배송 지연·리뷰 통계 분석](https://github.com/KyungminChang/team-oldest-olist-analysis/blob/main/notebooks/Distribution_hub/HY/%ED%86%B5%EA%B3%84%EA%B2%80%EC%A6%9D%28%EB%AC%BC%EB%A5%98%EC%9A%A9%29.ipynb) | 권역·배송 경로·상품군별 배송기간, 지연율과 리뷰 비교 |

## H&M · 상품 매출 분석

고객·상품·거래 데이터를 결합해 상품군별 매출 흐름을 비교한 팀 프로젝트입니다. 고객·상품·거래 테이블 결합과 구매일 변환, 상품군별 매출 집계와 시각화를 실습했습니다.

[LHY 브랜치 작업 노트북](https://github.com/KyungminChang/4team-commerce-first-project/blob/8867d6dbe56f6fb5714af81b8c7e1cb703965347/test.ipynb)

각 링크는 당시 작업한 팀 저장소의 노트북으로 연결됩니다. 재실행에는 프로젝트별 입력 데이터와 실행 환경이 필요합니다.
