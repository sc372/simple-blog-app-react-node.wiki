## 기술 스택 (tech stack)

### 핵심 모듈 (core lib)

- [react.js (v.16.8.6)](https://reactjs.org/)
- [CRA (v.3.0.1)](https://github.com/facebook/create-react-app) : 커뮤니티 공식 react app starter
- [react-app-rewired (v.2.1.3)]() : CRA 에서 webpack eject 하지 않고 사용하는 설정 도구
- [customize-cra (v.0.2.12)](https://github.com/arackaf/customize-cra) : react-app-rewired 와 함께 webpack 대신 사용하는 설정 도구
- [react-router (v.4.4.0.beta)](https://github.com/ReactTraining/react-router) : 라우팅 도구
- [redux (v.4.0.1)](https://github.com/reduxjs/redux) : 상태관리 라이브러리
- [redux-sagas (v.1.0.2)](https://github.com/redux-saga/redux-saga) : 사이드 이펙트 코드를 효과적으로 작성할 수 있는 도구
- [sass](https://sass-lang.com/) : 구조적으로 css 사용 가능
- [ramda.js](https://ramdajs.com/) : collection 핸들링을 돕는 함수형 라이브러리
- [moment (v.2.24.0)](https://momentjs.com/) : 시간 관련 포맷 도구
- [axios (v.0.19.0)](https://github.com/axios/axios) : http 통신을 위한 도구

### 정적 분석 (static analysis)

- [typescript (v.3.4.5)](https://www.typescriptlang.org/)
- [eslint with typescript (v.5.16.0)](https://eslint.org/) : 문법 검사 도구(js + ts)
- [prettier (v.1.17.1)](https://prettier.io/) : 코드 포매터

### 컴포넌트 라이브러리 (component lib)

- [antd](https://ant.design/) : ui component
- [react-cropper (v.1.2.0)](https://github.com/roadmanfong/react-cropper) : 이미지 사이즈 조절
- [react-infinite-scroll-component (v.4.5.2)](https://github.com/ankeetmaini/react-infinite-scroll-component) : 무한 스크롤
- [react-quill (v.1.3.3)](https://github.com/zenoamaro/react-quill) : 텍스트 에디터
- [react-responsive (v.6.1.2)](https://github.com/contra/react-responsive) : css 없이 screen size 핸들링 도구

## 프로젝트 설계도 (project tree)

````
├── build                                     : build 된 파일 모음
├── node_modules                              : npm 모듈 모음                         
├── public                                    : 정적 리소스 모음
├── src                                       : 정적 리소스 모음         
│ 	├── api 			      : api 통신을 위한 파일들                     
│ 	├── components			      : ui component 파일들                      
│ 	├── models 			      : model 파일들                      
│ 	├── pages 			      : page 파일들                      
│ 	├── redux 			      : react-redux 파일들(sagas 포함)                      
│ 	├── styles 			      : styles 파일들                     
│ 	├── test 			      : test 파일들                     
│ 	├── utils 			      : 유틸리티 파일들
│ 	├── App.tsx 			      : 라우트, helmet 정의 
│ 	├── index.tsx 			      : app 시작 지점
│ 	├── PrivateGuard.tsx 		      : route guard 핸들러
│ 	├── react-app-env.d.ts 		      : CRA 를 통해 만들어진 환경변수 정의 하는 파일로 추측됨(미사용)
│ 	├── Root.tsx 			      : redux store wrapping
│ 	└── serviceWorker.ts 		      : 브라우저 외부에서 다양한 기능들을 활용할 수 있도록 돕는 기능                     
├── typings                                   : type 정의
├── .env				      : 환경 변수 정의
├── .eslintrc.js			      : eslint 설정
├── .gitignore				      : git 제외 설정
├── .prettierrc 			      : prettierrc 설정
├── config-overrides.js			      : react-app-rewired 설정
├── package.json			      : npm 정보	
├── README.md  				      : read me
└── tsconfig.json			      : 타입스크립트 complie 설정
````

## 주요 특징 및 회고 (feature & retrospective)

- 정적분석도구(typescript, eslint, prettier) 의 강력한 정적 분석으로 실수를 줄일 수 있었다.

- [pure component](https://medium.com/@async3619/when-to-use-component-or-purecomponent-b810897a19a2) 를 거의 전부 구현(antd 의 의존성으로 modal에서의 폼 제외) 하였다. pure component 특징인 얕은 비교와 렌더링 을 최소화 할 수 있는 장점을 최대로 활용하기 위해서 였다. 과정 중에 렌더링과 비동기 로직과의 핸들링에 어려움이 있었다. [react hooks](https://velog.io/@velopert/react-hooks) 를 활용 하여 대안을 찾아 나갔다.

- redux model 설계시 객체 깊이가 깊은 모델을 설계 하지 않아야 reducer 로직 구현 및 객체 복사에 대한 비용을 줄일 수 있다. 로직이 복잡해짐에 따라 다시 설계를 하지 않으려면 처음 설계때 부터 모델 설계시 도메인을 잘 분리하고 크기가 크지 않게 설계 해야 로직 구현이나 비용이 적은 프로그램을 만들 수 있는 것 같다.

- ui, domain 모델을 분리하여 각 필요에 맞게 활용하였는데 설계시 좀 장황한 느낌은 있으나 로직 구현 및 데이터를 활용할 때에는 깔끔하고 오류를 줄일 수 있어서 좋았다.

- React.lazy 함수를 통해서 컴포넌트 지연평가를 적용하여 컴포넌트 를 원하는 시점에 로드 할 수 있도록 해서 비동기 통신과 컴포넌트의 논리적 구성에 대한 대응방법을 알 수 있었다.(route gaurd 에 적용)

- any 타입을 사용하지 않을 수 있도록 타입 정의를 꼼꼼하게 하는 것은 중요하나 시간이 많이 걸리는 작업이라서 적절한 타협을 했다.
