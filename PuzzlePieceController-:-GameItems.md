### void Start()
* Zoom In 시에 좌표, 회전 정보, 이동 방향, 움직이는 여부 (moveFlag) 초기화

***

### void Update()
* 현재 움직이는 조각이라면 방향에 맞게 이동시킴

***

### protected override void Interaction()
* PuzzleManager와 상호 작용하며, 퍼즐 조각이 움직이고 있는지 체크
* 아무 조각도 움직이고 있지 않다면 매니저로부터 해당 조각이 이동할 수 있는 방향을 받아 조각을 한 칸 이동