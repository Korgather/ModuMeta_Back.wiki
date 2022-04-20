## 01. 소개

모두의메타버스 ‘API 팩토리’는 게더타운이 제공하는 API 중 getMap 과 setMap API를 사용해 맵 데이터 백업, 사운드 오브젝트 삽입 기능을 제공하고있습니다.

게더타운 HTTP API 레퍼런스 링크:  [Gather HTTP API (notion.so))](https://www.notion.so/Gather-HTTP-API-3bbf6c59325f40aca7ef5ce14c677444)

![image](https://user-images.githubusercontent.com/35059497/164217677-3866558f-a06d-40ea-8f4e-1fefcdc961cc.png)


## 02. 게더타운 API 설명

<br/>

### a. getMap API

<br/>

getMap API는 apiKey 를 통해 Owner 권한이 있는 맵 인지를 판단하여 맵의 컨텐츠(오브젝트, 배경이미지 등)를 JSON 데이터로 응답해줍니다. 

<br/>

요청 방식 : GET, URL Parameter

**API 요청 예시** : https://api.gather.town/getMap?apiKey={apiKey}&spaceId={spaceId}&mapId={mapId}


<br/>

**URL 파라미터**

- apiKey : 게더타운에서 발급 받은 API KEY 
- spaceId : mapContent를 가져오고자 하는 본인 소유의 SpaceId
- mapId : mapContent를 가져오고자 하는 본인 소유의 MapId

<br/>

### b. setMap API

<br/>

setMap API는 apiKey 를 통해 Owner 권한이 있는 맵 인지를 판단한 후 요청한 spaceId, mapId에 mapContent를 적용합니다.

<br/>

요청 방식 : POST, JSON BODY

<br/>

**JSON 데이터**

- apiKey : 게더타운에서 발급 받은 API KEY 
- spaceId : mapContent를 적용하고자 하는 본인 소유의 SpaceId
- mapId : mapContent를 적용하고자 하는 본인 소유의 MapId
- mapContent : getMap을 통해 응답 받은 mapContent와 같은 형태의 JSON 데이터



