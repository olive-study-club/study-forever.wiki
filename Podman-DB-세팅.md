1. Podman 설치
    - `brew install podman`
2. Podman Machine 생성
    - `podman machine init`
3. Podman Machine 시작
    - `podman machine start`
4. MySQL 컨테이너 이미지 검색
    - `podman search mysql`
5. MySQL 이미지 Pull
    - `podman pull docker.io/library/mysql`
6. 컨테이너 실행
    - `podman run --name mysql-container -e MYSQL_ROOT_PASSWORD=[PASSWORD] -d -p 3306:3306 mysql:latest`
7. 컨테이너 확인
    - `podman ps -a`
7-1. 컨테이너 중지 / 삭제
    - `podman stop [CONTAINER NAME]`
    - `podman rm [CONTAINER NAME]`
8. MySQL 접속
    - `podman start mysql-container`
    - `podman exec -it mysql-container bash`
    - `mysql -u root -p`