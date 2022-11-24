# Unit Test?
- 우리가 짠 코드가 원하는 대로 돌아가는지 어떻게 확인 할 수 있을까요? 가장 쉽게 떠올릴 수 있는 방법은 직접 실행 시켜서 확인해보는 것입니다. 하지만 새로운 기능이 생기고 리팩토링이 될 때마다 같은 테스트를 해 볼 수는 없는 노릇입니다. 그럴 때 사용하는 것이 테스트 코드이고 여러 테스트 방법 중 유닛 테스트는 함수 단위로 테스트를 실행하는 것입니다.

# Mock
```typescript
@Injectable()
export class UserService {
  constructor(
    private readonly userRepository: UserRepository
  ) {}
  ...
  // 유저 전체 조회
  async findAll(): Promise<User[]> {
    return await this.userRepository.findAll();
  }
  ...
}
```
- 현재 프로젝트 코드의 일부입니다.
- findAll() 함수는 userRepository라는 인스턴스에 의존하고 있습니다. 
- 함수 단위로 테스트를 하기 위해서는 이런 의존성을 끊어야 합니다.
- 이럴 때 사용할 수 있는 것이 바로 mocking입니다. 즉 가짜 userRepository를 주입해줘서 사용한다는 뜻입니다.

# Spy
- mock은 가짜 객체를 주입하는 방식이라면 spy는 진짜 객체를 주입하는 방식입니다.
- 대신 내부의 일부를 임의로 테스트하는 방식입니다.
- mock은 가짜 객체이므로 그 내부의 의존성을 신경 쓰지 않아도 되지만, 내부 함수를 하나 하나 지정해줘야 하고, spy는 진짜 객체이므로 해당 객체가 의존성을 주입 받고 있으면 spy 객체에 또 의존성을 주입해줘야 한다. 하지만 spy의 경우 실제 객체이므로 이미 만들어진 내부 함수가 있어, 따로 함수를 지정해주지 않아도 됩니다.
- 간단히 말하자면 둘의 차이는 객체 자체를 가짜로 만드느냐, 객체 내부를 가짜로 만드느냐의 차이입니다.

# 적용해보기
`nest g res user`라는 명령어를 실행하면 아래와 같은 user.service.spec.ts라는 파일이 생성됩니다.
```typescript
import { Test, TestingModule } from '@nestjs/testing';

import { UserService } from './user.service';

describe('UserService', () => {
  let service: UserService;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [UserService],
    }).compile();

    service = module.get<UserService>(UserService);
  });

  it('should be defined', () => {
    expect(service).toBeDefined();
  });
});
```
- 테스트를 시 절대 경로를 읽을 수 없는 오류가 있을 수 있기 때문에 package.json의 "jest"에 해당 코드를 추가해줍니다. 
```
"jest": {
  "moduleNameMapper": {
    "^src/(.*)$": "<rootDir>/$1"
  },
}
```
- UserRepository를 주입 받아 findAll()을 작성한 후 해당 테스트를 실행해보면 실패가 발생합니다. 그 이유는 UserService는 UserRepository를 주입 받아 사용하고 있는데, 주입을 해주지 않았기 때문입니다.
- UserRepository 주입을 mock과 spy 두 가지 방식으로 테스트를 해봅시다.
## mock 방식
- 먼저 사용할 주입할 repository 객체를 만듭니다.
```typescript
const mockUserRepository = {
  findAll: jest.fn(),
};
```
- 여기서 jest.fn은 가짜 함수를 생성하기 위한 것이고, 이것을 통해 임의로 반환 값을 정할 수 있습니다. 
- providers에 주입 받을 타입과 실제로 주입할 객체를 명시해줍니다.
```typescript
providers: [
  UserService,
  {
    provide: UserRepository, // 주입할 타입
    useValue: mockUserRepository, // 실제로 주입할 객체
  },
],
```
- 이제 테스트 코드를 작성해 봅시다.
```typescript
  it('mock repository로 유저 전체 조회', () => {
    const userStub: User = {
      authProvider: 'google',
      authId: '12345',
      email: 'aa@gmail.com',
      username: 'abcde',
      _id: new Types.ObjectId('637f8ec80b9f9e762f47c269'),
      createdAt: '',
      updatedAt: '',
    };
    const users = [userStub]; 

    mockUserRepository.findAll.mockResolvedValue(users); // 비동기로 findAll의 반환값 지정

    service.findAll().then((result) => {
      expect(result).toEqual(users); // result의 결과가 users와 같으면 통과
    });
  });
```
- 해당 테스트를 수행하면 통과하는 것을 볼 수 있습니다.

![image](https://user-images.githubusercontent.com/63232876/203837017-afb6d9cf-08f8-46b9-9cb7-fe2c845d24d4.png)

- 전체 코드
```typescript
import { Types } from 'mongoose';
import { Test, TestingModule } from '@nestjs/testing';

import { User } from './entities/user.entity';
import { UserService } from './user.service';
import { UserRepository } from './user.repository';

const mockUserRepository = {
  findAll: jest.fn(),
};

const userStub: User = {
  authProvider: 'google',
  authId: '12345',
  email: 'aa@gmail.com',
  username: 'abcde',
  _id: new Types.ObjectId('637f8ec80b9f9e762f47c269'),
  createdAt: '',
  updatedAt: '',
};

describe('UserService', () => {
  let service: UserService;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        UserService,
        {
          provide: UserRepository,
          useValue: mockUserRepository,
        },
      ],
    }).compile();

    service = module.get<UserService>(UserService);
  });

  it('should be defined', () => {
    expect(service).toBeDefined();
  });

  it('mock repository로 유저 전체 조회', () => {
    const users = [userStub];

    mockUserRepository.findAll.mockResolvedValue(users);

    service.findAll().then((result) => {
      expect(result).toEqual(users);
    });
  });
});

```
## spy 방식
