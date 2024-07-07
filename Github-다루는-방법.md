1. 조직(olive-study-club) 레포지토리에서, 우측 상단의 `Fork` 버튼을 클릭한다.
![image](https://github.com/olive-study-club/study-forever/assets/113076211/5386f440-8dca-40cd-8592-0b8511ee36ea)

2. `OWner`에 본인 계정을 선택하고, `Create fork`버튼을 눌러 `olive-study-club`의 레포지토리를 내 레포지토리로 가져온다.
![image](https://github.com/olive-study-club/study-forever/assets/113076211/5d256d8b-80fd-463c-9495-13d7f9c43b87)

3. `Fork`된 내 레포지토리에서, 녹색 `<> Code` 버튼을 눌러 주소를 복사한다.
![image](https://github.com/olive-study-club/study-forever/assets/113076211/65d60482-4912-4b4c-a0e2-92434738515a)

4. 주소를 `git clone 주소` 명령어를 통해, 내 로컬 PC로 가져온다.

5. 내용을 추가하거나 수정하고, `git add .` 와 `git commit -m [커밋 메시지]`를 통해 `commit`한다.

6. `git push origin main`을 통해 내 `main` 브랜치의 변경을 원격(`remote`) 브랜치의 `main`로 `push`한다.

7. 내 레포지토리의 `Pull requests` 탭에서, `New pull request`를 통해 `pull request`를 요청한다.
![image](https://github.com/olive-study-club/study-forever/assets/113076211/755d3672-a279-4216-bd40-5d1ba8613a93)

8. `pull request`를 요청할 때, from 브랜치와 to 브랜치를 잘 확인하고 요청한다.
![image](https://github.com/olive-study-club/study-forever/assets/113076211/ffe2b1b6-54b4-43f2-8d19-85dd9e2f8a02)

9. 이 때 `Reviewers`는 상대를 선택한다.
![image](https://github.com/olive-study-club/study-forever/assets/113076211/e759d7fd-be08-4e48-8c46-5c674aea79c6)

10. 코드가 Merge되면, `git remote add upstream https://github.com/olive-study-club/study-forever.git`을 최초 1회 입력해 `olive-study-club`를 `upstream`이란 이름으로 등록한다.

11. `git fetch upstream main`를 통해 `main` 브랜치를 동기화한다.

12. `git rebase upstream/main`으로 `olive-study-club`의 `main` 브랜치와 로컬의 `main` 브랜치를 가져온다.
