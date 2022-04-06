* ### [2022-04-07]

Nexon Kart API를 통해서, API 요청에 따른 json 객체 분석을 시도하였음.

```
    if match_req.status_code == 200 :
        match_detail_date = match_req.json()
        count = 0 
        for i in range(0,len(match_detail_date['matches'])):
            for j in range(0,len(match_detail_date['matches'][i]['matches'])):
                match_map_list.append(match_detail_date['matches'][i]['matches'][j]['trackId'])
        for i in range(0,len(track_data)):
            for j in range(0,len(match_map_list)):
                if str(match_map_list[j]) == str(track_data[i]['id']):
                    print(track_data[i]['name'])
```

위와 같이 매칭 기록들의 trackId를 통해 어떤 맵을 플레이 하였는지 제공되는 track.json(메타데이터) 에서 조회하였다.

for문이 많아져 성능이 매우 좋지 않아 보이는데 어떻게 개선해야 하는지 Json에 대하여 공부를 좀 해야 할 듯 하다.

이렇게 조회한다면 내용들이 점점 파편화 되어 재조립하는게 어려워질 것 같은데, 하나의 매칭 데이터를 한 번에 분석할지, 지금처럼 파편화 한 후, 각 리스트들을
dictionary 객체로 조립할 지 고민이 크다. 확실한 것은 function으로 분리해서 하나씩 조회한 후, 각 데이터에 따른 리스트를 뽑아내 봐야할 것 같다.

각각 데이터들을 모아서 pandas dataframe 과 hadoop, kafka 같은 모듈을 활용하여 분산처리도 시도해 봐야할 것 같다.