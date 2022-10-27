# 8주차: QGIS를 활용하여 런던지역 호텔 수를 지도위에 구분하여 표현하기

## 문제
>[CASA Chapter 5](https://andrewmaclachlan.github.io/CASA0005repo/map-making.html)  Map Making에서  5.6.1부터 5.6.4까지 따라하기<br>OSM 자료뿐만아니라, AirBNB 부분도 다 따라하기
<br>
제출기한: 10월 31일 오후 3시30분까지


## 결과

## 해결방법
### 사진
<details>
<summary>접기/펼치기</summary>
<div markdown="1">

#### 자료 다운로드
London_Borough 자료는 이전에 사용했던 것을 그대로 사용합니다. `.shp` 파일을 이동시킬땐 같은 이름을 가진 다른 파일들도 함께 이동시켜줘야합니다.

OSM(Open Street Map)

Airbnb

#### OSM 좌표계 변환
London_Borough와 osm_pois 자료를 불러오고 해당 자료의 좌표계를 변환시켜주면 파일이 안보이게 됩니다. <br>
반드시 *_`레이어 재투영`_*을 해야합니다. [좌표계 재투영 설명](https://wikidocs.net/163656) 참고

#### OSM 특성값 추출
**특성으로 추출**

상단 바에서 "`데이터베이스`" > "`DB관리자`"에서 추출된 파일을 선택하고 "`테이블`"에 들어가면 값이 제대로 추출되었는지 한 번 더 확인 할 수 있다.<br>
"`DB관리자`"에서 데이터베이스에 포함되어 있는 파일을 제거 할 수도 있다.

**위치로 추출**


**위치로 결합**
위치로 결합시 주의점 
"`위치를 이용하여 속성을 결합(요약)`"을 사용해야 한다. "`위치에 따라 속성 결합`"을 사용하면 단순 결합만 되고 지역구 안에 호텔이 몇개 있는지 카운트 해주지 않는다.

#### Airbnb 좌표계 변환
ESPG-4326이므로 좌표계를 변환해준다.

#### 등급으로 구분하기

#### 같은 레이어 스타일 사용

#### 인쇄 조판기
[인쇄 조판기 지침서](https://docs.qgis.org/3.22/ko/docs/user_manual/print_composer/overview_composer.html)

#### UK 지도 
UK 지도는 [GADM United Kingdom](https://gadm.org/download_country.html)에서 `.shp` 파일을 다운로드 할 수 있다.
</div>
</details>

## 참고자료
[QGIS 기초 사용 방법](https://m.blog.naver.com/flyproject/221943073010)<br>
[QGIS 사용자 지침서](https://docs.qgis.org/3.22/ko/docs/user_manual/preamble/preamble.html)<br>
[좌표계 재투영 설명](https://wikidocs.net/163656)<br>
[인쇄 조판기 지침서](https://docs.qgis.org/3.22/ko/docs/user_manual/print_composer/overview_composer.html)<br>