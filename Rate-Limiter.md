Redis 사양: CPU 2개, 0.5 GB (AWS t3 medium 기준) [ElastiCache 사양표](https://docs.aws.amazon.com/ko_kr/ec2/latest/instancetypes/gp.html)

RDS 사양: CPU 2개, 1 GB (Aws t4g micro 기준) [RDS 사양표](https://aws.amazon.com/ko/rds/instance-types/)

인스턴스 사양: CPU 1개, 1 GB (Aws t2 micro 기준) [EC2 사양표](https://docs.aws.amazon.com/ko_kr/ec2/latest/instancetypes/gp.html)

### Rate Limiter 사용을 결심한 계기

#### 사용자 1,000명 200번 요청, 총 200,000번 요청
<img src="https://github.com/user-attachments/assets/1bb880b9-3b35-4289-b3be-2116474cebf6" width=500>

- 요청이 많을 때 서비스의 성능 저하를 방지하고, 자원을 효율적으로 분배하여 안정성을 높이고자 했다.
- 평균 응답 시간이 5~6초로 느린 상태를 개선하고, 빠르고 일관된 응답 속도를 제공하기 위해 Rate Limiter를 고려했다.
- 구글 리서치 자료에 의하면 응답시간이 5초이상 넘어가면 90% 이탈한다고 한다
- 평균 5초대인 시간으로는 이탈율을 막을 수 없을 것이다.
- 주문을 하는거라 캐시를 쓸 수도 없고 요청을 막아 예외를 보여주는 것이 더 좋은 UX를 가져다 줄 것이라 생각한다

https://chalk-catmint-578.notion.site/17d23fd2425580a0a68adb584ae3c23c?pvs=4

### Token Bucket을 선택한 이유
- 보편적으로 사용하는 알고리즘으로 구현이 쉽고 메모리 사용 측면에서 효율적이다
- 이벤트로 인해 짧은 시간 집중되는 트래픽도 처리 가능할 것이라 생각했다
- 무엇보다 GateWay에서 기본적으로 사용하는 알고리즘으로 따로 다른 알고리즘을 적용할 필요가 없다

### 튜닝하기
#### 선택: 버킷 용량 800, 초당 회복량 400
- 결론적으로 말하자면 버킷 용량 800, 초당 회복량 400을 선택했다.
- 서비스의 평균 **TPS(Traffic Per Second)**가 384인 상황에서 약간의 요청이 차단되더라도, 서버 과부하를 방지하고 전체적인 성능을 보장하기 위해 이러한 값으로 설정했다.
- **결론**:
  - 전체 요청량에서 단 `0.0845%`만이 RateLimiter에 걸렸고, 이는 서비스 안정성을 위해 감수할 수 있는 수준이라고 판단했다.
  - 선택한 값은 비정상적으로 과도한 요청을 차단하고, 자원을 효율적으로 분배하며, 서버의 처리 능력에 맞게 트래픽을 조정할 수 있다.
  - 결과적으로, 이 설정은 시스템의 가용성과 응답 속도를 최적화하면서 사용자 경험(UX)을 개선할 것으로 기대된다.

https://chalk-catmint-578.notion.site/Rate-Limiter-17e23fd242558034a2dbfaeb57ee1bee?pvs=4
#### 버킷 용량 1000, 초당 회복량 500
- 약 9분간 20만건을 처리할 수 있지만 응답시간을 보면 대부분 5초대로 그 이하로 내려가는건 없고 7초 8초가까이 걸린다
- 500, 1000은 현재 시스템상 전혀 RateLimiter를 사용하고 있지 않다

<img src="https://github.com/user-attachments/assets/7ae2c02c-d877-4910-8407-b8f673bfb4f9" width=500>

#### 버킷 용량 800, 초당 회복량 400
- 약 8분간 20만건의 요청을 처리할수 있다. 평균 5초대로 보이긴 하나 그래프의 곡선도 완만히 내려가고 있다
- 대부분의 요청을 처리할 수 있고, 200,000건의 요청 중에 단 169건, `0.0845%`만이 Rate Limiter에 걸렸다

<img src="https://github.com/user-attachments/assets/b0e983c5-c7a3-4813-a0f9-7df5c475e631" width=500>

#### 버킷 용량 360, 초당 회복량 750
- 단 6분만에 20만건의 요청을 처리했다
- 평균 2초, 3초대로 지금까지 했던 테스트중에서는 가장 빠른 모습을 보인다
- 하지만 그만큼 버려지는 요청이 많은데 76,564건이 RateLimiter에 걸렸다. 무려 `38.282%`에 해당하는 것으로 주문요청이 버려지는 숫자가 너무 많다고 판단했다

<img src="https://github.com/user-attachments/assets/d09ea056-7367-41a1-8f5b-4c174921760e" width=500>

https://chalk-catmint-578.notion.site/Rate-Limiter-17e23fd242558034a2dbfaeb57ee1bee?pvs=4

