# Feedback
프로젝트를 진행하며 받은 피드백과 트러블 슈팅 내용을 정리하는 페이지입니다.


## 2022.01.10 / 최우영 강사님 트러블 슈팅
- 검색 기능이 API를 통해 어디까지 가능할지, 안된다면 어떻게 구현해야지 할지 가이드라인 잡기.

- Usecase 수정 : 로그인을 하기 위한 기능으로 회원가입이 있으므로, 로그인 -> 회원가입으로 extend 하는 것으로 수정 필요.

- 발표 시, 라이브 시연의 경우 시연 시나리오를 구체적으로 구성하여 잘 통제된 상황에서 시연해야 한다. (의도치않은 화면을 보여주게 될 수 있음)

- 라이브 시연과 관련하여 부적절한 광고를 차단하기 위해 add block 익스텐션을 설치하거나, brave와 같은 브라우저를 사용 할 수 있다.


## 2022.01.11 / 야무 강사님 트러블 슈팅
- IE 브라우저 지원 관련
  - IE 지원 할 경우 core.js, generate runtime으로 폴리필 커버 가능
  - IE를 지원하지 않을 경우, 브라우저 감지하여 IE일 경우 안내 메시지와 모던 브라우저 다운로드 링크등을 제공하여 사용자 편의성을 제공해야 함

- Redux에서 ts 사용하기 위한 방법은 공식문서 참고하여 진행 할 것
  - [useSelector, useDispatch 사용에 대한 공식 문서](https://react-redux.js.org/using-react-redux/usage-with-typescript
)

- [createSlice를 사용할 때의 공식문서 (RTK)](https://redux-toolkit.js.org/api/createSlice)

- restProps를 사용하려면 ? [props: string]: any -> 이렇게 타입 선언해주기

- 이벤트 처리
  - 이벤트 속성의 타입을 지정해주어야 한다.(vscode에서 마우스 호버하면 가이드 다 나옴)
  - 핸들러에 핸들러 타입 혹은 이벤트에 이벤트 타입(React.FocuseEvent<HTMLDivElement>)을 지정하면 됨.

- API 통신 도구
  - useFetch 커스텀 훅 사용 가능하나, 간편한 대신 캐싱이 되지 않음
  - RTK Query의 Thunk를 쓰면 캐싱까지 가능 함. (다른 라이브러리 사용도 가능)

- 스토리북
  - 리덕스로 관리하는 state를 테스트하고 싶다면 global decorator를 만들어서 store에 연결하면 됨. (component decorator, story decorator도 있으므로 상황에 맞춰 선택적으로 활용)

- [캐러셀 접근성 참조 가이드 (WAI-ARIA)](https://www.w3.org/TR/wai-aria-practices/examples/carousel/carousel-1.html)

- 드롭다운 네비게이션 접근성 참조 (AOA11y 유튜브 채널 참고)
  - 리액트는 focusin, focusout 이벤트가 없기 때문에 Ref로 current target과 relate target을 비교하여 구분한다.

- styled-components 관련
  - transient props : 비표준 속성 사용시 $를 사용하여 DOM 요소에 표시되지 않도록 한다.
  - [transient props 공식 문서](https://styled-components.com/docs/api#transient-props)

- svg sprite 관련
  - svg sprite를 만들 수 있는 툴은 하기와 같은 것들이 있다.
  - [sprite bot](https://awesomeopensource.com/project/thomasjbradley/spritebot?...)
  - [svg sprite generator](https://svgsprite.com/tools/svg-sprite-generator/)
  - svg sprite를 만들어서 정적 파일(index.html)에 직접 넣고 id 값으로 접근하여 사용하거나, useMemo를 활용하여 최초 사용될 때 한번 붙이는 방식으로 캐싱하여 사용 할 수 있음
  - 정적 파일에 직접 넣고 사용 할 경우, 스토리북에 관련 html 추가해주어야 함 (로딩 스피너와 같은 원리)

- 반응형으로 작업 시 GNB의 구조가 달라지는 것에 대한 부분
  - 사용자 경험을 증대시키는 방향으로 개선 할 수 있음

- GIF 리스트를 mp4로 보여 줄 경우, 광과민성 발작 사용자를 고려하여 일시 정지 기능을 제공 할 수 있음. (검토해보자)

- gif를 mp4나 Webm으로 제공 할 때, video 태그에 캡션을 제공하지 않으면 접근성 위반되는 것인가?
  - 캡션은 권장일 뿐 강제사항은 아님. 더구나 사용자가 직접 올리는 항목에 대해서는 접근성 체크 항목으로 들어가지 않음.

- 애니메이션 사용 할 경우 [Framer Motion](https://www.framer.com/motion/)과 같은 라이브러리 사용 가능


## 2022.01.12 / 최우영 강사님 트러블 슈팅
- Sprint 단위의 모든 backlog를 주 52시간 계획에 맞춰 구성해야 함

- Issue_Template Assignee 없애고 issue에 대해 어떤 것인지, 어떤 의미인지 구체적인 리스트를 추가해야 함

- 중간에 commit이 필요할 때, git stash 사용

- upstream | origin의 commit을 merge할 때는 `feature branch`로 직접 하기 보다는 `feature finish` 때 하는 것이 좋음 ( 필요하면 rebase 사용 )

- 이전 issue에 대한 수정 사항이 생기면 예전 pull request를 reopen하거나 issue 해결을 위한 branch를 생성해서 해결 해야 함

- directory, naming, syntax에 대한 convention을 추가해야 함 

- 컴포넌트를 commit 할 때, 파일 단위보다는 동작 or 작업의 진행 단위로 해야 함

- response 404 페이지를 구현해야 함

- release는 sprint 단위로 해야 함 

- seo를 위한 robot.txt sitemap 설정하기 
    - [Robots.txt 파일 만들기[Google 검색 센터]](https://developers.google.com/search/docs/advanced/robots/create-robots-txt?hl=ko) 
    - [사이트맵 알아보기[Google 검색 센터]](https://developers.google.com/search/docs/advanced/sitemaps/overview?hl=ko)
    - [리액트 웹사이트 사이트맵 만들기](https://ujeon.medium.com/react-%EB%A6%AC%EC%95%A1%ED%8A%B8-%EC%9B%B9%EC%82%AC%EC%9D%B4%ED%8A%B8-%EC%82%AC%EC%9D%B4%ED%8A%B8%EB%A7%B5-%EB%A7%8C%EB%93%A4%EA%B8%B0-1116ff8b6c2a)