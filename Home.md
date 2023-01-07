# gitflow-branch 전략

### 새로운 기능 개발 루틴

```bash
0. git pull origin dev
1. 로컬 dev 브랜치에서 feat/기능이름 브랜치 생성(혹은 fix/버그이름 hotfix/급한버그)
2. feat/기능이름 에서 작업

[ ★ merge 하는 순서대로 커밋로그가 만들어지게 reabse 후 머지하기 ★ ]
3. git checkout dev
4. git pull origin dev //업데이트 후
5. git rebase dev //dev 브랜치를 통째로 들고와서 덮어쓰기

6. git push origin feat/기능이름
7. github에서 dev 브랜치로 PR -> 최소 한명이 리뷰 -> merge
```

나중에 dev 브랜치에서 큼지막한 작업이 모두 머지되면 배포할 브랜치로 머지시키고 이를 실서버에 배포


### PR 거절 시 루틴

```bash
1. Review 받은 내용 수정후 git add
2. git commit --amend를 통해 최신 commit 덮어쓰기
3. git push -f origin branch-name

위 과정을 진행하면 내가 수정한 부분이 자동으로 PR에 반영이 된다.
```

- **주의 사항**
    - 코드 리뷰를 받고 나면 자신의 PR은 스스로 merge한다
    - 직접 커밋은 feat(혹은 fix, hotfix)브랜치에만 한다
    - dev나 main 브랜치에는 환경 세팅 외엔 되도록 직접 커밋하지 말고 머지만 한다
    - merge 하는 순서대로 커밋로그가 만들어지게 reabse 후 머지하기
