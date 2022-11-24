# Unit Test?
- 우리가 짠 코드가 원하는 대로 돌아가는지 어떻게 확인 할 수 있을까요? 가장 쉽게 떠올릴 수 있는 방법은 직접 실행 시켜서 확인해보는 것입니다. 하지만 새로운 기능이 생기고 리팩토링이 될 때마다 같은 테스트를 해 볼 수는 없는 노릇입니다. 그럴 때 사용하는 것이 테스트 코드이고 여러 테스트 방법 중 유닛 테스트는 함수 단위로 테스트를 실행하는 것입니다.

# Mock
```typescript
  // 유저 전체 조회
  async findAll(): Promise<UserDocument[]> {
    return await this.userRepository.findAll();
  }
```
- 현재 프로젝트 코드의 일부입니다.
- findAll() 함수는 userRepository라는 인스턴스에 의존하고 있습니다. 
- 함수 단위로 테스트를 하기 위해서는 이런 의존성을 끊어야 합니다.
- userRepository를 사용해야 하는데, 진짜 userRepository를 사용할 수는 없습니다. 이럴 때 사용하는 것이 바로 mocking이다. 즉 가짜 userRepository를 주입해줘서 사용해야 한다는 뜻입니다.

# Spy
- mock은 가짜 객체를 주입하는 방식으로 spy는 진짜 객체를 주입하는 방식입니다.
- 대신 내부의 일부를 임의로 테스트하는 방식입니다.
- mock은 가짜 객체이므로 그 내부의 의존성을 신경 쓰지 않아도 되지만, 내부 함수를 하나 하나 지정해줘야 하고, spy는 진짜 객체이므로 해당 객체가 의존성을 주입 받고 있으면 spy 객체에 또 의존성을 주입해줘야 한다. 하지만 spy의 경우 실제 객체이므로 이미 만들어진 내부 함수가 있어, 따로 함수를 지정해주지 않아도 됩니다.
- 결국 둘의 차이는 객체 자체를 가짜로 만드느냐, 객체 내부를 가짜로 만드느냐의 차이다.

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
- 테스트를 하기 전 절대 경로를 읽을 수 없는 오류가 있을 수 있기 때문에 package.json의 "jest"에 해당 코드를 추가해줍니다. 
```
"jest": {
  "moduleFileExtensions": [
    "js",
    "json",
    "ts"
  ],
}
```
- UserRepository를 주입 받아 findAll()을 작성한 후 해당 테스트를 실행해보면 실패가 발생합니다. 그 이유는 UserService는 UserRepository를 주입 받아 사용하고 있는데, 주입을 해주지 않았기 때문입니다. 
- mock과 spy 두 가지 방식으로 테스트를 해봅시다.
## mock 방식

## spy 방식
