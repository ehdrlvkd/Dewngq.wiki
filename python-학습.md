[2022-04-07]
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

위와 같이 매칭 기록들의 trackId를 통해 어떤 맵을 플레이 하였는지 제공되는 track.json(메타데이터) 에서 조회하였다.\

for문이 많아져 성능이 매우 안좋아 보이는데 어떻게 개선해야하는지 Json에 대하여 공부를 좀 해야 할듯 하다.