# DTO와 Entity 간 변환 함수의 적절한 위치

해당 프로젝트에서는 Service 계층에 변환 함수를 만들어서 사용합니다.

## 1. Service 계층에서 변환 (간단한 경우)

간단한 프로젝트나 특정 비즈니스 로직을 가진 작은 규모의 애플리케이션에서는 Service 계층에서 DTO와 Entity 간의 변환을 처리할 수 있습니다.

- 장점: 코드가 간단하고 빠르게 구현할 수 있습니다.
- 단점: 프로젝트가 커질수록 서비스 계층이 비대해질 수 있고, 변환 로직이 여러 서비스에 중복될 수 있습니다.
- 사용 예:
  ```java
  @Service
  public class UserService {
      public UserDto toDto(User entity) {
          return new UserDto(entity.getId(), entity.getName(), entity.getEmail());
      }

      public User toEntity(UserDto dto) {
          return new User(dto.getId(), dto.getName(), dto.getEmail());
      }
  }
  ```

## 2. Mapper 클래스 사용 (비즈니스 로직 분리)

DTO와 Entity 간의 변환을 독립적인 `Mapper` 클래스로 분리하는 방법입니다. `Mapper`는 보통 `UserMapper`, `ProductMapper`처럼 각 엔티티마다 별도의 클래스로 작성하여 변환을
담당합니다.

- 장점: 서비스 계층의 책임을 분산하여 코드의 유지보수가 용이해집니다. 변환 로직이 모듈화되어 재사용 가능성이 높아집니다.
- 단점: 별도의 클래스를 추가하므로 클래스의 수가 늘어날 수 있습니다.
- 사용 예:
  ```java
  public class UserMapper {
      public static UserDto toDto(User entity) {
          return new UserDto(entity.getId(), entity.getName(), entity.getEmail());
      }

      public static User toEntity(UserDto dto) {
          return new User(dto.getId(), dto.getName(), dto.getEmail());
      }
  }
  ```

## 3. MapStruct와 같은 라이브러리 사용 (자동화된 변환)

변환 로직이 복잡해질 경우, `MapStruct`와 같은 매핑 라이브러리를 사용하면 반복적인 코드 작성을 줄이고 자동으로 변환 메서드를 생성할 수 있습니다.

- 장점: 변환에 필요한 boilerplate 코드가 줄어들고 컴파일 시점에 오류를 확인할 수 있습니다.
- 단점: 외부 라이브러리를 추가해야 하며, 특정 상황에서는 커스텀 매핑이 필요할 수 있습니다.
- 사용 예:
  ```java
  @Mapper(componentModel = "spring")
  public interface UserMapper {
      UserDto toDto(User entity);
      User toEntity(UserDto dto);
  }
  ```