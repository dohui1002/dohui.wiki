등교하면서 자주 이용하게 되는 지하철 1호선을 통해 실습해보고자, 이 주제를 선정하였습니다.

1.국가정공간포탈에서 부산의 연속 지적 shp파일을 다운받은 후, 레어이에 추가하여 지도에 나타냅니다.

![image](https://github.com/dohui1002/dohui/assets/144007594/963426b3-15b8-451a-bcc0-7a2bc46c4dbb)
![image](https://github.com/dohui1002/dohui/assets/144007594/09cd3501-287e-4788-be94-9eaf204ec9e8)
![image](https://github.com/dohui1002/dohui/assets/144007594/572bbd41-def2-4118-a4f9-e12478236d40)

2.공공데이터포털에서 부산 지하철 1호선의 각 역의 위치 정보를 포함하는 cvs 자료를 다운받습니다. 
'구분자로 분리된 텍스트'로 들어가 다운받은 csv파일을 레이어에 추가합니다.
![image](https://github.com/dohui1002/dohui/assets/144007594/ddb142da-aad6-4a2b-ab52-f623a3df2be1)
![image](https://github.com/dohui1002/dohui/assets/144007594/50ea949c-a9ed-45ec-9e35-59d13bb273f4)
![image](https://github.com/dohui1002/dohui/assets/144007594/132398cf-77c5-42d3-8ff9-2d85be4fc03e)

3.네이버 블로그에서 저장한 1호선 노선도의 사진을 지오레퍼런싱합니다. GCP 포인트는 12개를 잡은 후 잔여픽셀 값이 큰 두개를 제외하여 결과를 도출합니다.

![image](https://github.com/dohui1002/dohui/assets/144007594/b71c7234-ffd6-4fba-b5b3-714c2320152d)
![image](https://github.com/dohui1002/dohui/assets/144007594/a76a34a0-8046-496c-9eb6-58a044ec5080)

![image](https://github.com/dohui1002/dohui/assets/144007594/2998ec9d-a7fb-479c-9890-93200e71df68)

이후 투명도를 조절하여 마무리합니다.
![image](https://github.com/dohui1002/dohui/assets/144007594/6dc481c9-8ede-42ed-bed7-77bba14828a5)

각 역의 위치를 비교하였을 때, 오차가 있음을 확인할 수 있습니다. 

제가 생각해본 오차의 원인은, 저장한 그림은 지도가 간략하게 표현되어있어, GCP 포인트를 설정하는 과정에서 오차가 발생하였다는 것입니다. 

그리고, 다운받은 지도 그림이 100프로 정확하다고 믿을 수 없기에, 오차의 원인으로 생각해볼 수 있습니다.  
