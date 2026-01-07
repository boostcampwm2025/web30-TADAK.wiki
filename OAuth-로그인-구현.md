- 작성일: 2026.01.06
- 작성자: 김다연

> 목차

[Step1. 로그인을 위한 JWT, Passport를 알아보자](#Step1.-로그인을-위한-JWT,Passport를-알아보자)

[Step1-1. JWT, Passport 구현 과정](##Step1-1.-JWT,-Passport-구현-과정)

[Step2. Github 로그인을 위한 OAuth에 대해 알아보자](#Step2.-Github-로그인을-위한-OAuth에-대해-알아보자)

[Step2-1. OAuth 구현 과정](##Step2-1.-OAuth-구현-과정)

[Step3. 토큰의 안전성을 위한 Refresh Token에 대해 알아보자](#Step3.-토큰의-안전성을-위한-RefreshToken에-대해-알아보자)

[Step3-1. Refresh Token 구현 보안 강화: HttpOnly Cookie](##Step3-1.-Refresh-Token-구현)

[Step4. 보안과 안정성을 위한 Axios Interceptor 마이그레이션](#Step4.-보안과-안정성을-위한-Axios-Interceptor-마이그레이션)

[Step4-1. Axios Interceptor 구현](##Step4-1.-Axios-Interceptor-구현)

# Step1. 로그인을 위한 JWT, Passport를 알아보자
### JWT란?
로그인 유저를 위한 고유한 토큰을 생성할 때 JWT 모듈을 사용한다.
JWT(Json Web Token)는 당사자간에 정보를 JSON 개체로 안전하게 전송하기 위한 컴팩트하고 독립적인 방식을 정의하는 개방형 표준(RFC 7519)이다. 이 정보는 디지털 서명이 되어있어 신뢰할 수 있다. 즉 정보를 안전하게 전할 때 혹은 유저의 권한 같은 것을 체크하기 위해서 사용하는데 유용한 모듈이다.

### JWT 구조
<img width="564" height="205" alt="image" src="https://github.com/user-attachments/assets/bd713355-d1b9-4ce7-a987-a6ff95e76f57" />

**Header**
토큰에 대한 메타 데이터 포함(타입, 해싱 알고리즘 SHA256, RSA..)
```
{
  "alg": "HS256",
  "typ": "JWT"
}
```
**Payload**
유저 정보(issuser), 만료 기간(expiration time), 주제(subject) 등
```
{
  "sub": "1234567890",
  "name": "dayeon",
  "iat": 1516298022
}
```
**Verify Signature**
- 토큰이 보낸 사람에 의해 서명되었으며 어떤 식으로든 변경되지 않았는지 확인한 데 사용되는 서명
- 서명은 헤더 및 페이로드 세그먼트, 서명 알고리즘, 비밀/공개 키를 사용해 생성
- Secret 텍스트는 서버에 저장되어있는데 이를 활용하여 올바른 토큰인지 확인
```
HMACSHA256(
  base64UrlEncode(header) + "." + 
  base64UrlEncode(payload),
  Secret 텍스트
)
```

### JWT 사용 흐름
- 로그인 시: **유저 로그인 -> Hashing 알고리즘으로 토큰 생성 -> 토큰 보관**
- 인증 시: **클라이언트 -> 헤더에 토큰을 담은 요청 -> 서버**
	- 서버에서 요청에서 같이온 **header, payload**를 가져오고 서버안에 가지고 있는 **시크릿 텍스트**를 이용해서 Signature 부분을 다시 생성한다.
	- 이 두개가 일치하면 통과된다.

### Passport
JWT 모듈을 이용해서 토큰을 생성할 때 Passport 모듈을 함께 사용하게 되면 인증 과정을 쉽게 처리할 수 있다.

---

## Step1-1. JWT, Passport 구현 과정
### 0. 패키지 설치 
**인증 요청에 필요한 패키지 설치** 
- @nestjs/jwt
- @nestjs/passport
- passport
- passport-jwt

**Node용 OAuth2 인증 미들웨어**
- passport-github2

**devDependencies**
- @types/passport-github2
- @types/passport-jwt: passport-jwt를 위한 타입 정의 모듈

### 1. 애플리케이션에 Passport, JWT 모듈 등록하기
1. auth 모듈 imports에 JwtModule 설정 값 넣어주기
```tsx
// auth.module.ts
@Module({
  imports: [
    JwtModule.registerAsync({
      imports: [ConfigModule],
      useFactory: async (configService: ConfigService) => ({
        secret: configService.get<string>('JWT_SECRET'),
        signOptions: { expiresIn: '60m' },
      }),
      inject: [ConfigService],
    }),
  ],
})
```
- secret: 토큰을 만들 때 이용하는 Secret 텍스트
- expiresIn: 정해진 시간 이후에는 토큰이 유효하지 않게 된다. 한시간 지정.

2. PassportModule 등록
```tsx
@Module({
  imports: [
    PassportModule.register({ defaultStrategy: 'jwt' }),
    JwtModule.registerAsync({
      imports: [ConfigModule],
      useFactory: async (configService: ConfigService) => ({
        secret: configService.get<string>('JWT_SECRET'),
        signOptions: { expiresIn: '60m' },
      }),
      inject: [ConfigService],
    }),
  ],
})
```

### 2. Auth Service에 Jwt 등록하기
- 로그인 성공 시 JWT를 이용해서 토큰을 생성해주기 위해 constructor에서 `Auth Service`에 `Jwt Service`를 가져온다. 
- `login`: `jwtService.sign` 메서드를 사용하면 Secret + Payload을 합쳐서 access token을 만들어준다. (이때 토큰으로 정보읽기가 가능하기 때문에 payload에는 중요한 정보는 넣으면 안된다.)
- `validateUser`: 사용자가 GitHub 로그인을 시도했을 때, DB에 githubId를 가진 유저를 찾거나, 없으면 만드는 함수이다.
```tsx
// auth.service.ts
export class AuthService {
  constructor(
    private userService: UserService,
    private jwtService: JwtService,
  ) {}
  
  async login(user: User) {
    // 유저 토큰 생성 (Secret + Payload)
    const payload = { username: user.username, sub: user.id };
    return {
      accessToken: this.jwtService.sign(payload),
    };
  }
  
  async validateUser(details: Partial<User>): Promise<User> {
    if (!details.githubId) {
      throw new Error('Github ID not found');
    }
    const user = await this.userService.findByGithubId(details.githubId);
    if (user) return user;
    return this.userService.create(details);
  }
}
```

### 3. Passport, Jwt 사용해서 토큰 인증 후 유저 정보 가져오기
2번까지 수행한 결과, JWT로 토큰을 생성하면 유저가 요청을 보낼 때 Header에 토큰이 들어있다. 그리고 payload 안에 username과 sub를 넣어줬다.
이때 **토큰이 유효**한지(서버에서 secret text를 이용해서 알아내면) **payload 안에 들어있는 username을 이용**해서 DB 안에 있는 username에 해당하는 유저 정보를 모두 가져올 수 있다.
이러한 처리를 쉽게 해주는게 **Passport** 모듈이다.

- `jwt.strategy.ts` 파일 생성
```tsx
import { PassportStrategy } from '@nestjs/passport';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(configService: ConfigService) {
    super({
      // 토큰을 헤더 Bearer로 가져오기
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      // 토큰이 유효한지 체크
      secretOrKey: configService.get<string>('JWT_SECRET') ?? '',
    });
  }

  validate(payload: { sub: string; username: string }) {
    return { userId: payload.sub, username: payload.username };
  }
}

```
- **PassportStrategy** 클래스를 상속받아 사용한다. `passport-jwt` 패키지에서 가져온 Strategy를 사용하는 것이다.
- **secretOrKey**를 통해 토큰이 유효한지 체크가 되면 **validate** 메소드에서 **payload에 있는 유저 객체를 return 값으로 던져준다.**

# Step2. Github 로그인을 위한 OAuth에 대해 알아보자
### OAuth 더 안전한 상호작용
간편 로그인 서비스를 제공하기 위해 사용자가 가입된 서비스를 통해 로그인하는 것이다. 이때 가장 쉬운 방법은 사용자로부터 **그들의 서비스 아이디와 비밀번호를 직접 전달받아 저장하고 사용하는 것**이다. 이 방법은 간단하고 모든 기능을 사용할 수 있다는 강력한 장점이 있지만, **상당히 위험하고 우려되는 방식**이다.

사용자가 가입된 서비스의 API에 접근하기 위해서는 사용자로부터 권한을 위임 받아야 한다. 이 때 사용자의 비밀번호 없이도 권한을 위임 받을 수 있는 방법이 필요하다. 이를 위해서 고안된 기술이 **OAuth**이다.
OAuth는 사용자의 아이디와 비밀번호를 직접 공유하는 대신, '나의 서비스'와 '그들의 서비스(ex. 구글, 페이스북)'가 **안전하게 상호작용**할 수 있도록 '**액세스 토큰**'을 발급받아 사용하는 기술이다.
액세스 토큰은 사용자의 실제 비밀번호가 아니며, 특정 서비스의 전체 기능이 아닌 필요한 부분적인 기능만 허용하여 보안 위험을 크게 줄여준다.

### OAuth의 역할: 세 주체간의 핵심 관계를 명확히 알고가자
OAuth 개념에서 등장하는 헷갈릴만한 부분이 있다. 바로 위에서 등장한 세 가지의 주체의 용어 정의다. 
OAuth의 공식문서에 나와있는 내용은 다음과 같다.
- 사용자: **Resource Owner**: 자원 소유자, 사용자
- 나의 서비스: **Client**: 리소스 서버에 접속하는 서비스
- 그들의 서비스: **Resource Server**: 자원을 가진 서버
	- Authorization Server: 인증과 관련된 처리를 전담하는 서버

### OAuth의 등록
OAuth 클라이언트를 등록하기 위해서는 **클라이언트 ID, 클라이언트 시크릿, Authorized Redirect URIs** 세 가지 핵심 정보가 필요하다.
클라이언트 ID는 애플리케이션 식별자이며 외부에 노출되어도 괜찮지만, 클라이언트 시크릿은 비밀번호에 해당하므로 절대 외부에 노출해서는 안된다.

GitHub App OAuth 등록하기
- https://github.com/settings/applications/new

Redirect Url 설정
- http://localhost:3000/auth/github/return

환경 변수 설정
- Client ID
- Client Secret
- Callback URL

## Step2-1. OAuth 구현 과정

### 1. Github OAuth 인증 라우팅 및 콜백 처리
Step1-1. 3번에서 수행한 return 값은 `auth.controller`에서 **@UseGuards(AuthGuard())** 를 이용한 모든 요청의 Request Object에 들어간다.
- Guards는 인증 미들웨어이다. 지정된 경로로 통과가 허용된 사람과 허용되지 않는 사람을 서버에 알려준다.
- Guards의 역할로 잘못된 토큰 값이라면 401 에러가 발생한다.
```tsx
// auth.controller.ts
@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  @Get('github')
  @UseGuards(AuthGuard('github'))
  async githubLogin() {}

  @Get('github/return')
  @UseGuards(AuthGuard('github'))
  githubLoginCallback(@Req() req: { user: User }, @Res() res: express.Response) {
    const jwt = this.authService.login(req.user);
    res.redirect(`http://localhost:5173/login?token=${jwt.accessToken}`);
  }
}
```
-  `GET /auth/github` : GitHub 로그인 페이지로 리다이렉트하는 엔드포인트를 구현한다. 이때 githubLogin 내용에는 아무것도 들어가지 않아도 된다.
- `GET /auth/github/return`: GitHub 인증 후 콜백 처리 엔드포인트를 구현한다. 인증 완료 후 accessToken 발급을 하고, 해당 토큰을 쿼리에 담아 프론트엔드 로그인 페이지로 리다이렉트 시킨다.
### 2. Passport와 Github의 중개자
GitHub 로그인이 어떻게 동작해야 하는지 설정하고, 인증 성공 후 무엇을 할지 정의해야 한다. 
- `github.strategy.ts` 파일 생성
```tsx
import { Strategy } from 'passport-github2';

@Injectable()
export class GitHubStrategy extends PassportStrategy(Strategy, 'github') {
  constructor(
    private configService: ConfigService,
    private authService: AuthService,
  ) {
    super({
      clientID: configService.get<string>('GITHUB_CLIENT_ID') ?? '',
      clientSecret: configService.get<string>('GITHUB_CLIENT_SECRET') ?? '',
      callbackURL: configService.get<string>('GITHUB_CALLBACK_URL') ?? '',
      scope: ['user:email', 'user:profile'],
    });
  }

  async validate(
    accessToken: string,
    refreshToken: string,
    profile: { id: string; username: string; photos: { value: string }[] },
    done: (err: unknown, user: User | false, info?: unknown) => void,
  ) {
    const { id, username, photos } = profile;
    const user = await this.authService.validateUser({
      githubId: id,
      username,
      avatarUrl: photos?.[0]?.value,
    });
    done(null, user);
  }
}

```
- 마찬가지로 **PassportStrategy** 클래스를 상속받아 사용한다. 이때는 passport-github2 패키지에서 가져온 Strategy를 사용해야한다.
- super 클래스에서 Github에 설정을 전달한다. **clientID, clientSecret, callbackURL**을 설정하여 Github OAuth에 접근할 수 있도록 한다.
- 인증 성공 시 **프로필 정보(profile)** 를 추출하여 step1-1. 2번에서 정의해둔 `validateUser` 서비스를 호출한다.

### 3. 프론트엔트 OAuth 연동
```tsx
// LoginPage.tsx
  const handleGithubLogin = () => {
    const API_BASE_URL = import.meta.env.VITE_API_BASE_URL || '<http://localhost:3000>';
    window.location.href = `${API_BASE_URL}/auth/github`;
  };
```
- 백엔드 OAuth 엔드포인트(/auth/github)와 연동을 위해 로그인 버튼을 누르면 리다이렉트 처리를 해준다.

```tsx
  useEffect(() => {
    const token = searchParams.get('token');
    if (token) {
      localStorage.setItem('accessToken', token);
      navigate('/', { replace: true });
    }
  }, [searchParams, navigate]);
```
- 로그인에 성공했을 경우 URL 쿼리 파라미터에서 Access Token을 추출한다.
- 추출한 토큰을 로컬 스토리지에 저장하고 메인 페이지로 이동하는 로직 추가한다.

# Step3. 토큰의 안전성을 위한 Refresh Token에 대해 알아보자
[OAuth 2.0 RFC](https://datatracker.ietf.org/doc/html/rfc6749#section-1.5)
```
 +--------+                                           +---------------+
  |        |--(A)------- Authorization Grant --------->|               |
  |        |                                           |               |
  |        |<-(B)----------- Access Token -------------|               |
  |        |               & Refresh Token             |               |
  |        |                                           |               |
  |        |                            +----------+   |               |
  |        |--(C)---- Access Token ---->|          |   |               |
  |        |                            |          |   |               |
  |        |<-(D)- Protected Resource --| Resource |   | Authorization |
  | Client |                            |  Server  |   |     Server    |
  |        |--(E)---- Access Token ---->|          |   |               |
  |        |                            |          |   |               |
  |        |<-(F)- Invalid Token Error -|          |   |               |
  |        |                            +----------+   |               |
  |        |                                           |               |
  |        |--(G)----------- Refresh Token ----------->|               |
  |        |                                           |               |
  |        |<-(H)----------- Access Token -------------|               |
  +--------+           & Optional Refresh Token        +---------------+
```

### Refresh Token의 필요성
Access Token은 사용자의 정보를 담고 있기 때문에 보안상 만료 시간을 짧게(예: 1시간) 설정한다. 하지만 만료될 때마다 사용자가 다시 로그인해야 한다면 사용자 경험이 매우 나빠질 것이다.

이를 해결하기 위해 **Refresh Token**을 도입한다.
- **Access Token**: 짧은 만료 시간 (API 접근용)
- **Refresh Token**: 긴 만료 시간 (Access Token 재발급용)

Access Token이 만료되면, 클라이언트는 Refresh Token을 서버로 보내 새로운 Access Token을 발급받는다.

## Step3-1. Refresh Token 구현 (보안 강화: HttpOnly Cookie)
초기에는 LocalStorage에 저장하는 방식을 고려할 수 있지만, 이는 **XSS(교차 사이트 스크립팅) 공격**에 취약하다. 공격자가 JS로 토큰을 탈취할 수 있기 때문이다.
따라서 보안을 위해 **HttpOnly Cookie** 방식을 채택한다.
- **HttpOnly**: JavaScript로 접근 불가능 (XSS 방어)
- **Secure**: HTTPS 통신에서만 전송 (Sniffing 방어)

### 1. DB에 Refresh Token 저장 (WhiteList 전략)
토큰 탈취 시 해당 토큰을 무효화하거나, 알 수 없는 기기에서의 갱신을 막기 위해 DB에도 매핑 정보를 저장한다.
```typescript
// user.entity.ts
@Column({ type: 'text', nullable: true })
refreshToken: string | null;
```

### 2. Refresh Token 저장 및 쿠키 설정
로그인 성공 시, Access Token은 Body로, Refresh Token은 **HttpOnly Cookie**로 내려준다.
```typescript
// auth.controller.ts
@Get('github/return')
@UseGuards(AuthGuard('github'))
async githubLoginCallback(@Req() req, @Res() res) {
	const { accessToken, refreshToken } = await this.authService.login(req.user);
	// 보안 쿠키 설정
	res.cookie('refreshToken', refreshToken, {
	httpOnly: true, // JS 접근 불가
	secure: process.env.NODE_ENV === 'production', // HTTPS만 허용
	path: '/',
	maxAge: 7 * 24 * 60 * 60 * 1000 // 7일
});

res.redirect(`http://localhost:5173/login?token=${accessToken}`);
}
```

### 3. Refresh Token으로 Access Token 재발급
Guard와 Strategy를 통해 쿠키에서 토큰을 추출하고 검증한다.
- `refresh-jwt.strategy.ts`: `req.cookies['refreshToken']`에서 토큰 추출.

# Step4. 보안과 안정성을 위한 Axios Interceptor 마이그레이션
### 문제점: fetch와 동시성 문제 (Concurrency Issue)
초기 구현에서는 `fetch` 함수를 감싼 `fetchWithAuth` 헬퍼 함수를 사용하여 401 에러 시 토큰을 갱신했다.
하지만 웹 앱 특성상 페이지 로드 시 **여러 API 요청이 동시에 발생**할 수 있다.
1. A 요청 -> 401 에러 -> 갱신 시도
2. B 요청 -> 401 에러 -> 갱신 시도
3. A가 갱신 성공 -> DB의 Refresh Token 변경됨
4. B의 갱신 요청 도착 -> **이전 Refresh Token**으로 요청했으므로 **실패(로그아웃)**

이러한 **Race Condition**을 해결하기 위해 요청을 "줄 세우는" **Queue** 시스템이 필요하며, 이를 위해 **Axios**와 **Interceptor**를 도입한다.
## Step4-1. Axios Interceptor 구현
### 1. Request Interceptor: 토큰 자동 부착
매번 헤더 설정을 할 필요 없이, 요청 직전에 LocalStorage의 Access Token을 자동으로 넣어준다.
```typescript
// axios.ts
axiosInstance.interceptors.request.use((config) => {
	const token = localStorage.getItem('accessToken');
	if (token) {
	config.headers.Authorization = `Bearer ${token}`;
	}
	return config;
});
```

### 2. Response Interceptor: 401 핸들링과 Queue
401 에러가 발생했을 때, 무작정 갱신을 요청하는 것이 아니라 **"이미 갱신 중인가?"(`isRefreshing`)** 를 확인한다.
```typescript
let isRefreshing = false;
let failedQueue = [];

axiosInstance.interceptors.response.use(
(response) => response,
async (error) => {
	// 401 발생 시
	if (error.response?.status === 401) {
	// 1. 이미 누군가 갱신 중이라면? -> 큐에 줄 서기 (Promise 반환)
	if (isRefreshing) {
	return new Promise((resolve) => {
	failedQueue.push({ resolve });
	}).then((token) => {
	// 내 차례가 오면 새 토큰으로 재시도
	error.config.headers.Authorization = `Bearer ${token}`;
	return axiosInstance(error.config);
	});
}

// 2. 내가 첫 번째라면? -> 갱신 깃발 꽂기
isRefreshing = true;
try {
	// 토큰 갱신 요청 (쿠키 자동 전송)
	await axios.post('/auth/refresh');
	// 3. 큐에 대기 중인 요청들 모두 해소 (Resolve)
	processQueue(null, newAccessToken);
	// 나도 재시도
	return axiosInstance(error.config);
	} catch (err) {
		// 실패 시 모두 로그아웃
		processQueue(err, null);
		logout();
	} finally {
		isRefreshing = false; // 깃발 내리기
		}
	}
		return Promise.reject(error);
	}
);
```
### 기대 효과
이러한 구조로 변경함으로써 얻는 이점은 다음과 같다.
1. **Race Condition 예방**: 동시에 수십 개의 요청이 실패해도, 서버에는 단 **한 번**의 갱신 요청만 보내지며 나머지는 대기 후 성공한 토큰을 공유받는다.
2. **보안 강화**: Refresh Token이 메모리나 LocalStorage가 아닌 **HttpOnly Cookie**에만 존재하여 탈취가 불가능하다.
3. **유지보수성**: API 호출 코드가 간결해지고, 인증 로직이 한곳(`axios.ts`)에 집중되어 관리가 쉬워진다.