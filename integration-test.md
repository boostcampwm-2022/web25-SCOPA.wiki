# 문제점
1. 테스트 DB와 개발 DB가 분리되지 않습니다.
    - 테스트를 위해 데이터를 넣으면 그 데이터가 그대로 보존되어 개발에 영향을 끼칠 수 있고 NoSQL을 사용하기 때문에 정합성에 문제가 발생할 수 있습니다.
2. 세션을 테스트할 수 없습니다.
    
    ```jsx
    export class UserController {
    	...
    	@Post('/register')
      async register(
        @Body() userDto: CreateUserRequestDto,
        @Session() session: Record<string, any>,
      ) {
        if (!session.auth) { // <- 세션이 없으므로 실패하게 됩니다.
          throw errors.NOT_OAUTH_LOGGED_IN;
        }
        if (session.userId) {
          throw errors.LOGGED_IN;
        }
        ...
      }
    ```
    
    - 저희 프로젝트는 로그인을 구현했고 세션을 통해 권한을 확인하고 있습니다. 현재 구현한 API에는 세션을 확인하는 로직들이 많습니다.
    - 하지만 세션을 설정을 하지 않았기 때문에 인가가 되지 않고 대부분 실패하여 정확한 테스트를 할 수가 없습니다.

# DB 분리

- DB를 분리하기 위해 repository unit test에서도 사용한 `mongodb-memory-server`를 활용해보겠습니다.

## MongoMemoryServer 설정

```typescript
let mongod: MongoMemoryServer;

export const rootMongooseTestModule = (options: MongooseModuleOptions = {}) =>
  MongooseModule.forRootAsync({
    useFactory: async () => {
      mongod = new MongoMemoryServer();
      const mongoUri = mongod.getUri();
      return {
        uri: mongoUri,
        ...options,
      };
    },
  });

export const closeInMongodConnection = async () => {
  if (mongod) await mongod.stop();
};
```


- 

### 환경 설정

```tsx
"test:int": "jest -- .*\\integration.spec\\.ts$",
```

- 스크립트에 해당 명령을 입력해 줍니다.
- 

```tsx
//app.module.ts
@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: '.env',
    }),
		// 변경 사항
    process.env.NODE_ENV === 'test'
      ? MongooseModule.forRootAsync({
          useFactory: async () => {
            const mongo = await MongoMemoryServer.create();
            const mongoUri = mongo.getUri();
            return {
              uri: mongoUri,
            };
          },
        })
      : MongooseModule.forRoot(process.env.MONGO_URL, {
          dbName: process.env.DB_NAME,
        }),
    AuthModule,
    UserModule,
    LikeModule,
  ],
})
```

- 환경 변수에 따라 test일 경우에는 메모리DB, 아닐 경우 기존에 쓰던 MongoDB Atlas를 사용하도록 수정했습니다.