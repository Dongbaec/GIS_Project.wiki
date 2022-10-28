# 8주차: QGIS를 활용하여 런던지역 호텔 수를 지도위에 구분하여 표현하기

## 문제
>[CASA Chapter 5](https://andrewmaclachlan.github.io/CASA0005repo/map-making.html)  Map Making에서  5.6.1부터 5.6.4까지 따라하기<br>OSM 자료뿐만아니라, AirBNB 부분도 다 따라하기
<br>
제출기한: 10월 31일 오후 3시30분까지


## 결과

![week8_result](https://user-images.githubusercontent.com/95234243/198289779-73529e84-f91b-4abd-989e-2bbe5bcc3411.png)

## 해결방법
### 사진
<details>
<summary>접기/펼치기</summary>
<div markdown="1">

#### 자료 다운로드
London_Borough 자료는 이전에 사용했던 것을 그대로 사용합니다. `.shp` 파일을 이동시킬땐 같은 이름을 가진 다른 파일들도 함께 이동시켜줘야합니다.


<img width="589" alt="1  OSM 다운로드" src="https://user-images.githubusercontent.com/95234243/198539226-a6db68d5-8815-4a29-a92f-c9d6bc05e193.png"><br>
▲ OSM(Open Street Map)


<img width="1033" alt="1  airbnb 다운로드" src="https://user-images.githubusercontent.com/95234243/198539316-a2b7f57e-39c5-4ff9-b9a0-a87c87b655ec.png"><br>
▲ Airbnb<br>
airbnb `listing.csv`파일은 꼭 "**london**" 파일인지 확인하고 다운로드 받아야한다.


<img width="386" alt="1  worldcities_shapefile" src="https://user-images.githubusercontent.com/95234243/198539516-94337fb8-0765-4661-bf4f-05627336479a.png"><br>
▲ World cities 쉐이프 파일


<img width="618" alt="1  GADM 다운로드" src="https://user-images.githubusercontent.com/95234243/198541975-d5a37794-7330-42af-acfe-6e50aaa9df89.png"><br>
▲ GADM 영국 쉐이프파일

[GADM United Kingdom](https://gadm.org/download_country.html) 여기서 다운로드 할 수 있다.


#### 프로젝트 생성
- 프로젝트를 다른이름으로 저장하면 `.qgz` 확장자로 저장된다.
- geopackage를 생성하면 `.gpkg` 생성자로 생성된다.
- 프로젝트의 좌표계도 ESPG 27700으로 변경해준다.


#### OSM 좌표계 변환
London_Borough와 osm_pois 자료를 불러오고 해당 자료의 좌표계를 변환시켜주면 파일이 안보이게 된다. <br>
반드시 *_`레이어 재투영`_*을 해야한다. [좌표계 재투영 설명](https://wikidocs.net/163656) 참고

<img width="1440" alt="레이어 재투영_1" src="https://user-images.githubusercontent.com/95234243/198542743-d9b8a671-a7a8-498f-a91b-e64ea44a1be0.png">

<img width="1440" alt="레어어 재투영_2" src="https://user-images.githubusercontent.com/95234243/198542690-a8d69855-c874-44f4-9be9-3c3f817fed43.png">


#### OSM 특성값 추출
**특성으로 추출**
<img width="1440" alt="OSM_특성으로 추출" src="https://user-images.githubusercontent.com/95234243/198564399-c54f04b9-3c5c-4dd7-846f-63e06eac0785.png"><br>

<img width="1440" alt="DB관리자 테이블" src="https://user-images.githubusercontent.com/95234243/198565017-260b4c40-c1f3-4e1f-adbd-36e6364a1d33.png">

▲ 상단 바에서 "`데이터베이스`" > "`DB관리자`"에서 추출된 파일을 선택하고 "`테이블`"에 들어가면 값이 제대로 추출되었는지 한 번 더 확인 할 수 있다.<br>
"`DB관리자`"에서 데이터베이스에 포함되어 있는 파일을 제거 할 수도 있다.



**위치로 추출**


**위치로 결합**
위치로 결합시 주의점 
"`위치를 이용하여 속성을 결합(요약)`"을 사용해야 한다. "`위치에 따라 속성 결합`"을 사용하면 단순 결합만 되고 지역구 안에 호텔이 몇개 있는지 카운트 해주지 않는다.

#### Airbnb 좌표계 변환
ESPG-4326이므로 좌표계를 변환해준다.

#### Airbnb 속성으로 추출
<img width="1440" alt="airbnb_속성으로 추출_" src="https://user-images.githubusercontent.com/95234243/198566868-38d3c7ed-25d8-4ddc-9efd-3cda81fe470b.png">
<br>
▲ airbnb 속성에서 선택속성: `availability_365` 연산자: `=` 값: `365`으로 한다.


#### Airbnb 위치로 추출
<img width="1440" alt="airbnb_위치로 추출" src="https://user-images.githubusercontent.com/95234243/198565724-6e02d2b9-0419-4a1e-8138-813c4baaf6db.png">
▲ 런던 지역구 내에 있는 airbnb만 선택한다.

#### Airbnb 위치로 결합
이후 `위치를 이용하여 속성을 결합(요약)`을 이용하여 London_borough 쉐이프 파일에 결합시킨다.

#### 등급으로 구분하기

#### 같은 레이어 스타일 사용
<img width="1440" alt="스타일 저장" src="https://user-images.githubusercontent.com/95234243/198569204-84e190dd-c371-4523-801f-9c903b537ceb.png"><br>
<img width="1440" alt="스타일 불러오기" src="https://user-images.githubusercontent.com/95234243/198569222-6725cbb5-847a-428b-9888-8e536602a9af.png">
▲ 스타일을 저장하고 불러오면 분류값도 동일하게 지정된다.


#### 인쇄 조판기
<img width="1440" alt="인쇄 조판기_1" src="https://user-images.githubusercontent.com/95234243/198567395-0e968535-884b-41ab-b607-39c7fec0c62b.png"><br>

자세한 사항은 [인쇄 조판기 지침서](https://docs.qgis.org/3.22/ko/docs/user_manual/print_composer/overview_composer.html)참조

인쇄 조판기는 QGIS 메인 화면에 있는 지도를 옮겨서 만든다.

#### UK 지도 
UK 지도는 [GADM United Kingdom](https://gadm.org/download_country.html)에서 `.shp` 파일을 다운로드 할 수 있다.(앞에서 설명함)

좌표계를 ESPG 27700으로 변경해준다.

이후 `world_cites.shp`파일도 불러오고, 좌표계를 ESPG 27700으로 변경해준다. 

그리고 특성으로 추출로 영국의 도시이름만 추출한다.

이후 영국 폴리곤과 영국 도시 포인터를 겹쳐서 보이게 한다.

<img width="1440" alt="city name label" src="https://user-images.githubusercontent.com/95234243/198568330-02ac89ec-36ac-46b7-8119-844060f30bf0.png"><br>
▲ 이후 포인터에 각 포인터에 라벨을 설정해준다.<br>
[label 사용 지침서](https://docs.qgis.org/3.22/ko/docs/training_manual/vector_classification/label_tool.html?highlight=label)<br>

<img width="1440" alt="결과사진" src="https://user-images.githubusercontent.com/95234243/198567968-3e17d7e0-4143-437c-b856-aca0e6c88e1f.png"><br>
▲ 마지막으로 인쇄 조판기에 런던 지도를 올려주고 마무리한다.

</div>
</details>

## 참고자료
[QGIS 기초 사용 방법](https://m.blog.naver.com/flyproject/221943073010)<br>
[QGIS 사용자 지침서](https://docs.qgis.org/3.22/ko/docs/user_manual/preamble/preamble.html)<br>
[좌표계 재투영 설명](https://wikidocs.net/163656)<br>
[인쇄 조판기 지침서](https://docs.qgis.org/3.22/ko/docs/user_manual/print_composer/overview_composer.html)<br>
[label 사용 지침서](https://docs.qgis.org/3.22/ko/docs/training_manual/vector_classification/label_tool.html?highlight=label)<br>