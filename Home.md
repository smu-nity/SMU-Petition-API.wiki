## 패키지 구조
```javascript
com
ㄴ example
    ㄴ graduation
        ㄴ domain
        |   ㄴ account
        |   | ㄴ controller
        |   | ㄴ dto
        |   | ㄴ entity
        |   | ㄴ exception
        |   | ㄴ repository
        |   | ㄴ service
        |   ㄴ auth
        |   ㄴ graduation
        |   ㄴ qna
        | ...
        ㄴ global
            ㄴ auth
            ㄴ common
            ㄴ config
            ㄴ error
            ㄴ infra
            ㄴ util
```

## 브랜치 전략
```javascript
|-- main
    |-- develop ✅
        |-- feature/<#issue number>
```

## 커밋 메시지 구조
- **`✨ feat: <commit message> (#issue_number)`**

## 커밋 메시지 종류
| 이모티콘 |         문자         |   커밋 유형    |         설명         | 
| :-------: |:------------------:|:----------:|:------------------:|
|:sparkles: |    `:sparkles:`    |   `feat`   |     새로운 기능 추가      |
|:bug:|      `:bug:`       |   `fix`    |       버그 수정        |
|:memo: |       `:memo:`       |   `docs`   |     문서 수정 (md 파일)     |  
|:recycle: |     `:recycle:`      | `refactor` |      코드 리팩토링       |
|:lipstick: |     `:lipstick:`      |  `style`   |      코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우       |
|:white_check_mark:| `:white_check_mark:` |   `test`   |   테스트 코드, 리팩토링 테스트 코드 추가   |
|:rocket: | `:rocket:` |  `chore`   | 패키지 매니저 수정 (Dockerfile, gradle, sh, yml) |
|:fire: | `:fire:` |  `delete`   | 코드/파일 삭제 |
|:ambulance: | `:ambulance:` |    `!hotfix`     | 급하게 치명적인 버그를 고쳐야 하는 경우 |


## 이슈
1. 이슈 생성 후 PR
2. 코드 리뷰를 통한 피드백 후 `approve`
3. `develop` 브랜치 `merge`

## ERD (Entity Relationship Diagram)
![smunity](https://private-user-images.githubusercontent.com/63601183/295880024-bb43614a-f4b9-4d1b-b47c-ad22a7e0dcc8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDYxMDA1NDQsIm5iZiI6MTcwNjEwMDI0NCwicGF0aCI6Ii82MzYwMTE4My8yOTU4ODAwMjQtYmI0MzYxNGEtZjRiOS00ZDFiLWI0N2MtYWQyMmE3ZTBkY2M4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAxMjQlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMTI0VDEyNDQwNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTI0ZWE2NDlhMDdlYzk2NGFjNWIzODIzMzQwNjY1YmQyY2M2YWQ5ZTA3Nzg5YmMzZmYwOTlmZGEwY2Y0MmJhZWYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.aMlwRydvhEbU44q_zvSGpdDNX_VAP39SydHOe6UaIbU)
