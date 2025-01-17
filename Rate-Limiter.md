Redis 사양: CPU 2개, 0.5 GB (AWS t3 medium 기준) [ElastiCache 사양표](https://docs.aws.amazon.com/ko_kr/ec2/latest/instancetypes/gp.html)

RDS 사양: CPU 2개, 1 GB (Aws t4g micro 기준) [RDS 사양표](https://aws.amazon.com/ko/rds/instance-types/)

인스턴스 사양: CPU 1개, 1 GB (Aws t2 micro 기준) [EC2 사양표](https://docs.aws.amazon.com/ko_kr/ec2/latest/instancetypes/gp.html)

### Rate Limiter 사용을 결심한 계기
https://chalk-catmint-578.notion.site/17d23fd2425580a0a68adb584ae3c23c?pvs=4
<img src="https://github.com/user-attachments/assets/d78fdb8e-1906-4199-924b-b38ca335e468" width=800>

- 위 차트에서 알 수 있듯이, 동시 사용자 수가 많아질수록 실패율이 급증하고 있다.
- 이벤트나 특정 상황에서 사용자가 집중적으로 몰리면, 주문을 처리했음에도 불구하고 DB에 데이터가 저장되지 않거나, 너무 느려서 사용자가 도중에 이탈하는 상황이 발생한다.
- 이를 방지하고 시스템의 안정성을 높이기 위해 Rate Limiter를 도입하여 과도한 요청을 제한하고, 성능 저하를 막으려 한다.
- 절대적인 수치는 아니지만 해당 표를 근거로 제한을 두려고 한다
- 약 5분 동안 92400의 요청을 보내면 92400 / 5 / 60이 1초에 보내는 요청의양 즉 TPS는 308이므로 초당 회복할 수 있는 버킷은 300으로 잡는다
- 최대 용량은 600으로 잡는다. 사용자의 수에 따라 TPS 320도 가능한 결과도 있다
<img src="https://github.com/user-attachments/assets/82a3664b-2914-456e-8215-347de31ace94" width=500>

### Token Bucket을 선택한 이유
- 보편적으로 사용하는 알고리즘으로 구현이 쉽고 메모리 사용 측면에서 효율적이다
- 이벤트로 인해 짧은 시간 집중되는 트래픽도 처리 가능할 것이라 생각했다
- 무엇보다 GateWay에서 기본적으로 사용하는 알고리즘으로 따로 다른 알고리즘을 적용할 필요가 없다

### 튜닝하기
https://chalk-catmint-578.notion.site/Rate-Limiter-17e23fd242558034a2dbfaeb57ee1bee?pvs=4
