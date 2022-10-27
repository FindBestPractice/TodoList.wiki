# 1. Git 관련 Convention

## Commit Message 

* Conventional Commit 방식 따름
```
<type>[optional scope]: <description>

[optional body]

[optional footer]


// 예제
feat(signup): 회원가입 API 연결 및 회원가입 포맷 작성 

PR close: #3999


// 예제
feat(docs-infra): add v8 to the version picker 
in the navbar(#35196)

The v8.angular.io should be ready shortly.

PR Close #35196
```

## Commit Type
`type(optional scope): 내용의 형태`이며, `:`뒤에만 space가 있음
* `feat` : 새로운 기능 추가 및 기존 기능 변경
* `fix` : 버그 수정 (기존 기능 변경 없이 bug 수정하는 경우)
* `BREAKING CHANGE` : API 호환성 바뀌거나 라이브러리 변경하는 경우 사용, type과 colon 사이에 `!` 를 삽입
* 그 외 custom type
    * `docs` : 문서 수정
    * `style` : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
    * `design` : CSS 등 사용자 UI 디자인 변경
    * `refactor` : 코드 리펙토링
    * `test` : 테스트 코드, 리펙토링 테스트 코드 추가
    * `chore` : 빌드 업무 수정, 패키지 매니저 수정

## Git Flow
![Git FLow](https://user-images.githubusercontent.com/106301980/198237744-4dea3bf7-60ee-42f3-8e74-7c26b77207f3.png)

## PR Convention
* feature 브랜치(작업) 단위로 PR을 작성하며 web/android 브랜치로 merge 후 develop 브랜치로 PR을 보낸다.
* “[기능] 제목”형식으로 PR 제목을 작성한다.
* 내용은 템플릿의 형식을 따른다.
```
## :lock: 관련 이슈(닫을 이슈)
- (close #issueNumber) 형식으로 닫을 이슈를 명시해주세요.
## :white_check_mark: 작업 내용
- Todo1
- Todo2
## :hammer: 변경 로직
- 내용을 적어주세요.
```

# 2. ESLint & Prettier
## Prettier
```
// .prettierrc
{
  "printWidth": 120, 
  "tabWidth": 2, 
  "endOfLine": "lf", 
  "arrowParens": "always", 
  "singleQuote": true, 
  "semi": true,
}
```
## ESLint
```
//.eslintrc
{
  "extends": ["react-app", "plugin:prettier/recommended"],
  "rules": {
    "no-var": "error", // var 금지
    "no-multiple-empty-lines": "error", // 여러 줄 공백 금지
    "no-console": ["error", { "allow": ["warn"] }], // console.log() 금지
    "eqeqeq": "error", // 일치 연산자 사용 필수 
    "dot-notation": "warn", // 가능하다면 dot notation 사용
    "no-unused-vars": "warn", // 사용하지 않는 변수 금지
    "react/jsx-key": "error", // 반복문으로 생성하는 요소에 key 강제
    "react/destructuring-assignment": "warn", // state, prop 등에 구조분해 할당 적용
    "react/jsx-pascal-case": "warn", // 컴포넌트 이름은 PascalCase로
    "react/no-direct-mutation-state": "warn", // state 직접 수정 금지
    "react/jsx-no-useless-fragment": "warn", // 불필요한 fragment 금지
    "react/no-unused-state": "warn", // 사용되지 않는 state
    "react/self-closing-comp": "warn", // 셀프 클로징 태그 가능하면 적용
    "react/jsx-curly-brace-presence": "warn", // jsx 내 불필요한 중괄호 금지
  }
}
```

# 3. Coding Convention
* 프로젝트 구조
    * 폴더명: 카멜케이스 <복수>
    * 파일명: 파스칼케이스
        * FileName.jsx로 작성하되, apis, utils 폴더 하위 파일의 경우 js로 작성
```
[src]
⌙ [components]
	⌙ Player.jsx
	⌙ Recorder.jsx
⌙ [pages]
	⌙ AudioProgram.jsx
⌙ [styles]
	⌙ GlobalStyles.jsx
	⌙ Theme.jsx
⌙ [modules]
	⌙ store.jsx
	⌙ configStore.jsx
⌙ [hooks]
	⌙ hooks.jsx
⌙ [apis]
	⌙ apis.js
⌙ [utils]
	⌙ utils.js
```
* 변수명은 `카멜케이스`, 함수명은  `파스칼케이스`
* 컴포넌트 함수는 `화살표 함수` 형태로 사용
```
export const 함수이름 = () => {
	...코드
}
```
* 기능 함수도 `화살표 함수` 사용
```
const 함수이름 = () => {
	...코드
}
```

# 4. css 속성 작성순서 (권장)
```
1. display
2. list-style
3. position
4. float
5. clear
6. width / height
7. padding / margin
8. border / background
9. color / font
10. text-decoration
11. text-align / vertical-align
12. white-space
13. other text
14. content
```
* rem to pixel 함수 만들어서 pixel로 쓰기