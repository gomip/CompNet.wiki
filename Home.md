Welcome to the CompNet wiki!

# Assignment #1 Socket Programming - Client

## bzero((char *) &sin, sizeof(sin));
* 버퍼에 있는 값을 전부 0으로 설정
* 첫번째 인자 : 버퍼를 가리키는 포인터 / 두번째 인자 : 버퍼 크기 

## sin.sin_port=htons(SERVER_PORT);
* 포트 값을 호스트 바이스 정렬에서 네트워크 바이트 정렬로 바꿔준다.

