2023년도 2학기 측량학2 과제 #2의 일환으로 다음의 절차들을 수행하였다.

1. shp 파일 불러오기
2. 스프레드 시트 파일 불러오기 후 분석 
3. 지오레퍼런싱

대전의 경우, 한국과학기술원(KAIST) 및 각종 정부출연연구기관(한국지질자원연구원, 한국원자력연구원 등)들이 다수 분포하고 있다. 따라서 타 지역에서 대전으로 출장을 가게 되는 대학원생들이 많은 실정이므로, 이들의 출장 일정을 효율적으로 개선하기 위하여 대전의 숙박 시설과 정부출연연구기관들의 위치 분포를 탐색하였다.

1. shp 파일 불러오기

![image](https://github.com/Yujunsam/Yujunsam/assets/144430348/30a16fb3-ee5f-45f6-be5b-e58d377becc6)

국가공간정보포털에서 대전의 행정구역시군구 경계에 대한 shp 파일을 다운로드 하였다.

![image](https://github.com/Yujunsam/Yujunsam/assets/144430348/fa3991e9-3b8c-475b-94f1-99b1fb2bfbbb)

이후, QGIS에 대전 경계구역에 관한 shp 파일 및 openstreetmap을 불러오기 하였다.
또한 두 지도에 대한 좌표계 보정을 수행하였다.

2. 스프레드 시트 파일 불러오기 후 파일 분석

![image](https://github.com/Yujunsam/Yujunsam/assets/144430348/6993d6d5-f452-4e6d-b0e2-2a92c9cc0037)

공공데이터포털을 이용하여 대전광역시의 숙박업소에 대한 정보를 csv 파일로 다운로드 하였다.

![image](https://github.com/Yujunsam/Yujunsam/assets/144430348/5935d8e6-a8bf-4159-b30f-282910393d50)

대전 숙박업소 정보 테이블에는 호텔 구분, 업체명, 주소, 전화번호, 객실 수 및 홈페이지 주소의 6개의 필드로 구성되어 있었으며, 총 객체 수는 133개임을 확인하였다.

![image](https://github.com/Yujunsam/Yujunsam/assets/144430348/c32967e8-0e53-454c-834c-20ae701bd8eb)

대전의 행정지역시군구 경계 파일과의 조인을 위하여 엑셀을 이용하여 지역 필드를 추가하였다.
이후, 결합 작업을 진행하였다.

3. 지오레퍼런싱

대전 내 위치한 KAIST 및 정부출연연구기관들의 위치를 나타낸 지도의 jpg 파일 다운로드 하였다. 이후 래스터 내 지오레퍼런서에 들어가 다운로드한 jpg 파일을 불러오기 하였다.
 
![image](https://github.com/Yujunsam/Yujunsam/assets/144430348/1980a13f-7881-4c4b-9f1a-790f339527f2)

정부출연연구기관 및 대전지역 거점 대학교들을 기준으로 총 10개의 GCP를 설정하였다.

![image](https://github.com/Yujunsam/Yujunsam/assets/144430348/eac136a7-95cd-4f88-93da-948f19e7c4cd)

대전 지역의 정부출연연구기관을 중심으로 진행한 지오레퍼런싱 결과 사진은 다음과 같다.

![image](https://github.com/Yujunsam/Yujunsam/assets/144430348/66e7bd37-65a4-4cf5-9681-315fe8d12014)
























