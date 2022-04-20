# 01. 소개

모두의메타버스 ‘API 팩토리’는 게더타운이 제공하는 API 중 getMap 과 setMap API를 사용해 맵 데이터 백업, 사운드 오브젝트 삽입 기능을 제공하고있습니다.

게더타운 HTTP API 레퍼런스 링크:  [Gather HTTP API (notion.so))](https://www.notion.so/Gather-HTTP-API-3bbf6c59325f40aca7ef5ce14c677444)

![image](https://user-images.githubusercontent.com/35059497/164217677-3866558f-a06d-40ea-8f4e-1fefcdc961cc.png)

# 02. 게더타운

## 1. 게더타운 API 설명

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

<br/>

## 2. getMap과 setMap을 이용한 음악 오브젝트 삽입

![image](https://user-images.githubusercontent.com/35059497/164221002-4808bb07-8783-4155-be4a-3a5f1a1ff948.png)

이용자가 API Factory 메뉴에서 양식을 채운뒤, 배경음악 넣기 버튼을 누르면  
게더타운의 getMap API를 이용해 mapContent를 JSON 형태로 응답 받은 후,  
응답 받은 mapContent 중 Object 리스트에 음악 Object를 추가해, setMap API를 이용해 맵에 적용시킵니다.

<details>
<summary> setMusic 메소드 </summary>
<div markdown="1">

```java
    public String setMusic(GatherTownSetMapRequestDto requestDto) {

        String apiUrl = "https://api.gather.town/api/setMap";

        AtomicBoolean success = new AtomicBoolean(false);

        GatherTownMapResponseDto gatherTownMap = getMap(requestDto.getApiKey(),
                                                        requestDto.getSpaceId(),
                                                        requestDto.getMapId());

        //음악 Object ID 값과 같은 것이 있는지 찾는다.
        //있다면 해당 오브젝트의 데이터만 교체.
        gatherTownMap.getObjects().forEach(gatherTownObject -> {
            if(gatherTownObject.id.equals(requestDto.getId())){
                gatherTownObject.setX(requestDto.getX());
                gatherTownObject.setX(requestDto.getX());
                gatherTownObject.setY(requestDto.getY());
                gatherTownObject.sound.setSrc(requestDto.getSrc());
                gatherTownObject.sound.setLoop(requestDto.getLoop());
                gatherTownObject.sound.setVolume(requestDto.getVolume());
                gatherTownObject.sound.setMaxDistance(requestDto.getMaxDistance());
                success.set(true);
            }
        });
        //없다면 새로운 오브젝트를 만들어서 넣는다.
        if (!success.get())
        {
            GatherTownSampleMusic gatherTownSampleMusic = new GatherTownSampleMusic();
            gatherTownSampleMusic.setX(requestDto.getX());
            gatherTownSampleMusic.setY(requestDto.getY());
            gatherTownSampleMusic.sound.setSrc(requestDto.getSrc());
            gatherTownSampleMusic.sound.setLoop(requestDto.getLoop());
            gatherTownSampleMusic.sound.setVolume(requestDto.getVolume());
            gatherTownSampleMusic.sound.setMaxDistance(requestDto.getMaxDistance());
            gatherTownSampleMusic.setId(requestDto.getId());
            gatherTownMap.getObjects().add(gatherTownSampleMusic);
        }

        requestDto.setMapContent(gatherTownMap);
        requestDto.setSpaceId(requestDto.getSpaceId().replace("/", "\\").replace("%20", " "));

        HttpHeaders headers = new HttpHeaders();
        headers.set(HttpHeaders.ACCEPT, MediaType.APPLICATION_JSON_VALUE);
        headers.setContentType(MediaType.APPLICATION_JSON);
        HttpEntity<GatherTownSetMapRequestDto> entity = new HttpEntity<>(requestDto, headers);
        return restTemplate.exchange(
                apiUrl,
                HttpMethod.POST,
                entity,
                String.class
        ).getBody();

    }
```

</div>
</details>

<details>
<summary>getMap 응답을 받는 ResponseDto</summary>
<div markdown="1">

```java
@NoArgsConstructor
@Getter
@Setter
@JsonInclude(JsonInclude.Include.NON_NULL)
public class GatherTownMapResponseDto {
    private String mostRecentUpdateId;
    private List<Long> dimensions;
    private String foregroundImagePath;
    private List<Object> spaces;
    private String collisions;
    private Boolean isTemplate;
    private String backgroundImagePath;
    private Long objectSizes;
    private Boolean useDrawnBG;
    private List<Object> assets;
    private String id;
    private Boolean isPublic;
    private List<Object> announcer;
    private List<Object> spawns;
    private String version;
    private List<GatherTownObject> objects;
    private List<Object> portals;


    @Getter
    @Setter
    @JsonInclude(JsonInclude.Include.NON_NULL)
    static class Space{
        public int y;
        public int x;
        public String spaceId;
        public Boolean colored;
    }

    @Getter
    @Setter
    @JsonInclude(JsonInclude.Include.NON_NULL)
    static class Spawn
    {
        public int x;
        public int y;
    }

    @Getter
    @Setter
    @JsonInclude(JsonInclude.Include.NON_NULL)
    static class GatherTownObject {
        public int y;
        public List<String> _tags;
        public String templateId;
        public int orientation;
        public int scale;
        public String color;
        public int width;
        public int height;
        public String previewMessage;
        public String highlighted;
        public int x;
        public String id;
        public String _name;
        public Properties properties;
        public int type;
        public String normal;
        public double offsetX;
        public double offsetY;
        public int distThreshold;
        public Sound sound;
        public int key;
        public String extensionClass;
        private Object entity;

        @Getter
        @Setter
        @JsonInclude(JsonInclude.Include.NON_NULL)
        static class Sound{
            public String src;
            public int maxDistance;
            public double volume;
            public Boolean loop;
        }

        @Getter
        @Setter
        @JsonInclude(JsonInclude.Include.NON_NULL)
        static class Properties
        {
            public String hash;
            public ExtensionData extensionData;
            public Boolean closed;

            @Getter
            @Setter
            @JsonInclude(JsonInclude.Include.NON_NULL)
            static class ExtensionData
            {
                public Images images;
                public List<Entry> entries;

                @Getter
                @Setter
                @JsonInclude(JsonInclude.Include.NON_NULL)
                static class Entry
                {
                    public String value;
                    public String type;
                    public String key;
                    public String requiredLevel;
                }
                @Getter
                @Setter
                @JsonInclude(JsonInclude.Include.NON_NULL)
                static class Images
                {
                    public String closedHighlighted;
                    public String openNormal;
                    public String openHighlighted;
                    public String closedNormal;
                }
            }
        }
    }
}
```

</div>
</details>

<details>
<summary>게더타운 음악 Object 예시</summary>
<div markdown="1">

```java

@NoArgsConstructor
@Getter
@Setter
@JsonInclude(JsonInclude.Include.NON_NULL)
public class GatherTownSampleMusic extends GatherTownMapResponseDto.GatherTownObject {

    private String _name = "Sound Emitter (Bar/Restaurant) Ambience";
    private String templateId = "SoundEmitterBarAmbience - 3u3pREPN_1Ymg7Cx-jS5f";
    private String objectPlacerId = "mXaETfP5wkMKYWBNQzlKOKVI8KE2";
    private int height = 3;

    private Properties properties;
    private double offsetY = 16;
    private double offsetX = 16;
    private int width = 2;
    private int type = 0;
    private int x = 0;
    private int y = 0;
    private String color = "#9badb7";
    private List<String> _tags = new ArrayList<>();
    private String id = "SoundEmitterBarAmbience - 3u3pREPN1Ymg7Cx-jS5f_71aded18-8e5e-41e6-b5ba-c7b00265533f";
    public Sound sound = new Sound();
    private String highlighted = "https://cdn.gather.town/storage.googleapis.com/gather-town.appspot.com/internal-dashboard/images/NPfLjUOZ89A2gGdTCHsL-";
    private String normal = "https://cdn.gather.town/storage.googleapis.com/gather-town.appspot.com/internal-dashboard/images/4uyTiJdT700i7__UEsgWL";
    private int orientation = 0;

}

```

</div>
</details>


# 03. 젭(Zep)

### Zep 에서 제공하는 API가 생기면 업데이트 예정



