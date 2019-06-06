## 기술 스택 (tech stack)

- OOP (object oriented programming)
- [Mango framework](https://github.com/MrARC/Mango)

### 핵심 모듈 (core lib)

- [node.js (v.10.1.5.3)]()
- [express.js (4.16.4)](https://expressjs.com/ko) : nodejs micro 웹 프레임워크
- [pg (v.7.10.0)](https://node-postgres.com/) : postgresql 라이브러리
- [typeorm (v.0.2.9)](https://typeorm.io/) : typescript 지원 orm
- [jsonwebtoken (v.8.4.0)](https://github.com/auth0/node-jsonwebtoken) : json web token 라이브러리
- [typeDI (v.0.8.0)](https://github.com/typestack/typedi) : [의존성 주입(DI)](https://ko.wikipedia.org/wiki/%EC%9D%98%EC%A1%B4%EC%84%B1_%EC%A3%BC%EC%9E%85) 라이브러리
- [routing-controller (v.0.7.7)](https://github.com/typestack/routing-controllers) : express.js 에서 활용 가능한 controller(http, routing) 라이브러리
- [winston (v.3.1.0)](https://github.com/winstonjs/winston) : logger 라이브러리
- [ramda.js](https://ramdajs.com/) : collection을 핸들링을 돕는 함수형 라이브러리
- [moment (v.2.24.0)](https://momentjs.com/) : 시간 관련 포맷 도구
- [axios (v.0.19.0)](https://github.com/axios/axios) : http 통신을 위한 도구

### 정적 분석 (static analysis)

- [typescript (v.3.4.5)](https://www.typescriptlang.org/)
- [tslint (v.5.12.0)](https://palantir.github.io/tslint/) : 문법 검사 도구
- [prettier (v.1.17.1)](https://prettier.io/) : 코드 포매터

## 프로젝트 설계도 (project tree)

````
├── dist                                      : build 된 파일 모음
├── node_modules                              : npm 모듈 모음                         
├── public                                    : 정적 리소스 모음
├── src                                                
│ 	├── api.v1 			      : api ver.1
│ 	│ 	├── auth                      : auth (jwt)
│ 	│ 	├── blog                      : blog CRUD
│ 	│ 	├── blog-comment              : blog-comment CRUD
│ 	│ 	├── blog-comment-comment      : blog-comment-comment CRUD
│ 	│ 	├── common                    : 공통 사용 객체
│ 	│ 	└── user                      : user CRUD
│ 	├── database			                            
│ 	│ 	└── database.ts               : database 세팅 및 연결 기능
│ 	├── handlers 			                           
│ 	│ 	├── api_error.handler.ts      : api error 핸들링 객체
│ 	│ 	└── api_response.handler.ts   : api 응답 핸들링 객체
│ 	├── helpers 			      : page 파일들  
│ 	│ 	├── authorization_check...    : auth 체크 객체
│ 	│ 	└── current_user_check...     : jwt decoding 을 통해 사용자 확인 객체                   
│ 	├── logger 			      :                       
│ 	│ 	└── logger.service.ts         : winston logger 객체
│ 	├── middleware 			      
│ 	│ 	├── error.middleware.ts       : error 미들 웨어
│ 	│ 	├── http_logging.middleware.ts: http logging 미들웨어
│ 	│ 	└── not_found.middleware.ts   : 찾을 없는 요청에 대한 처리 미들웨어                     
│ 	├── migration 			      : database migration                     
│ 	├── utils 			      
│ 	│ 	└── json.utils.ts             : json wrapper util 객체
│ 	├── app.ts 			      : application init 객체 
│ 	└── www.ts 		              : 서버 동작에 대한 객체                     
├── tests                                     
├── .env				      : 환경 변수 정의
├── .tslint.json			      : tslint 설정
├── .gitignore				      : git 제외 설정
├── .prettierrc 			      : prettierrc 설정
├── ecosystem.config.js			      : [pm2](https://massivcode.com/5) 를 활용한 배포 동작 세팅
├── ormconfig.json			      : typeorm 설정
├── nodemon.json			      : dev 모드에서 watch를 위한 [nodemon](https://nodemon.io/) 설정
├── package.json			      : npm 정보	 
└── tsconfig.json			      : 타입스크립트 complie 설정
````

## 주요 특징 및 회고 (feature & retrospective)

- [Mango framework](https://github.com/MrARC/Mango) 를 활용하여 작업하였는데 java의 spring framework 장점인 DI 기반으로 디자인이 되어 있어서 node.js 환경에서 spring 과 비슷한 작업이 가능하였다

- typeorm을 사용하여 DB 모델을 설계하고 객체를 만들어서 비교적 안정적으로 서버 코드 관리를 할 수 있었다.

- typescript 를 통해 nodejs 에서 oop 프로그래밍을 하는 것은 javascript 를 주로 사용해오던 입장에서 아직 익숙하지 않는 지점은 많지만 oop 개념에 대한 학습과 java를 동시에 학습하는 것 같은 효과가 있다.

- image 파일은 base64 포맷으로 문자열로 컬럼에 저장하였는데, 장점으로는 일반 문자열 처럼 데이터 핸들링이 간편하고 정적 리소스를 따로 관리하지 않아도 되다. 단점으로는 용량이 37% 정도 늘어나는 단점이 있다.

- 정적분석도구(typescript, tslint, prettier 의 강력한 정적 분석으로 실수를 줄일 수 있었다.

- any 타입을 사용하지 않을 수 있도록 타입 정의를 꼼꼼하게 하는 것은 중요하나 시간이 많이 걸리는 작업이라서 적절한 타협을 했다.

