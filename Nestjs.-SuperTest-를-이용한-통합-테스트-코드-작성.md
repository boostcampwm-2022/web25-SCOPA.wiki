프로젝트를 진행하면서 개발한 로직들의 테스트 코드를 작성하는 것은 많은 이점이 있습니다.

오늘은 그 중에서 SuperTest 라이브러리를 이용한 통합 테스트 방법에 대해서 알아보고자 합니다.

# 왜 SuperTest 인가?
SuperTest 는 내부적으로 nestjs 또는 express 서버를 구동시켜서 가상의 요청을 보낸 뒤 결과를 검증할 수 있습니다.

SuperTest 라이브러리를 사용하는 가장 큰 이유는 Nest.js 로 프로젝트를 구성했을 때, 기본적으로 제공하는 라이브러리이면서 공식 문서의 (Testing 파트)[https://docs.nestjs.com/fundamentals/testing#end-to-end-testing]에서 Http 요청을 포함한 테스트를 진행할 때 사용하는 방법을 이야기하고 있습니다.

# 설치
```shell
npm i -D supertest @types/supertest
```
설치하기 위한 명렁어지만, nestjs 로 프로젝트를 구성하면 기본적으로 설치되어있습니다.

# SuperTest 사용 예시
예시를 통해 사용 방법을 알아보기에 앞서서, 참고 사항을 말씀드리겠습니다.
- 기본적으로 SuperTest + Jest 방식으로 코드를 작성했습니다. 기본적인 Jest 를 이용하기 위한 틀에 SuperTest 의 기능을 추가했다고 생각하시면 될 것 같습니다.
- 예시에서 통합 테스트하고자 하는 내용은 저희 프로젝트의 Like 모듈(controller + service + repository)입니다.
- 기본적으로 저희 프로젝트는 MongoDB 를 사용하고 있기 때문에, Repository Layer 의 동작까지 확인하기 위해서는 `mongodb-memory-server` 패키지가 필요합니다. 해당 패키지를 사용하는 방법은 [다음 글](https://github.com/boostcampwm-2022/web25-SCOPA/wiki/mongodb-memory-server-%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EB%8B%A8%EC%9C%84-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%8B%9C-mongoDB-%EC%9D%98%EC%A1%B4%EC%84%B1-%EC%A0%9C%EA%B1%B0)을 참고하시면 좋을 것 같습니다.

```tsx
import * as request from 'supertest';
import { Test } from '@nestjs/testing';
import { INestApplication } from '@nestjs/common';

describe('Like 모듈 통합 테스트', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const module = await Test.createTestingModule({
      imports: [LikeModule],
    })

    app = module.createNestApplication();
    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  it('GET /api/like/:id', () => {
    return request(app.getHttpServer()).get('/api/like/1').expect(200);
  });
}
```
위 코드가 SuperTest 를 이용하기 위한 가장 기본적인 틀 입니다.


```tsx
// 전체 코드
import * as request from 'supertest';
import { Test } from '@nestjs/testing';
import { INestApplication } from '@nestjs/common';
import { MongoMemoryServer } from 'mongodb-memory-server';
import { connect, Connection, Model } from 'mongoose';
import { getModelToken } from '@nestjs/mongoose';

import { User, userSchema } from 'src/user/entities/user.entity';
import { Like, likeSchema } from './entities/like.entity';
import { LikeModule } from './like.module';

describe('Like 모듈 통합 테스트', () => {
  let app: INestApplication;
  let mongod: MongoMemoryServer;
  let mongoConnection: Connection;
  let userModel: Model<User>;
  let likeModel: Model<Like>;

  beforeAll(async () => {
    mongod = await MongoMemoryServer.create();
    const uri = mongod.getUri();
    mongoConnection = (await connect(uri)).connection;
    userModel = mongoConnection.model(User.name, userSchema);
    likeModel = mongoConnection.model(Like.name, likeSchema);

    const module = await Test.createTestingModule({
      imports: [LikeModule],
    })
      .overrideProvider(getModelToken(User.name))
      .useValue(userModel)
      .overrideProvider(getModelToken(Like.name))
      .useValue(likeModel)
      .compile();

    app = module.createNestApplication();
    await app.init();
  });

  afterAll(async () => {
    await mongoConnection.dropDatabase();
    await mongoConnection.close();
    await mongod.stop();
    await app.close();
  });

  afterEach(async () => {
    const collections = mongoConnection.collections;
    for (const key in collections) {
      const collection = collections[key];
      await collection.deleteMany({});
    }
  });

  it('GET /api/like/:id', () => {
    return request(app.getHttpServer()).get('/api/like/1').expect(200);
  });
});
```