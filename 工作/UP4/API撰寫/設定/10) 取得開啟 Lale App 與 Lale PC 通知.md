## Controller

```java
// 10) 取得開啟 Lale App 與 Lale PC 通知  
@GetMapping("/{companyId}/{module}")  
@PreAuthorize("isAuthenticated()")  
public ApiResponse<Map<String, Object>> getEimNotification(@PathVariable String companyId, @PathVariable String module){  
    boolean result = getEimNotificationUseCase.execute(companyId, module);  
    return ApiResponse.success(Map.of("isEimNotification", result));  
}

```
1. 沒有 request body，故直接傳入就好。  response 只是很簡單的一個值，也不用做 response,. 

## UseCase

```java
public interface GetEimNotificationUseCase {  
    Boolean execute(String companyId, String module);  
}
```

## Service

```java 
@Service  
@RequiredArgsConstructor  
public class GetEimNotificationService implements GetEimNotificationUseCase {  
    private final ModuleSettingQueryPort moduleSettingQueryPort;  
  
    @Override  
    @Transactional(readOnly = true)  
    public Boolean execute(String companyId, String module){  
        return moduleSettingQueryPort.findNotificationSetting(companyId, module);  
    }  
}

```

## QueryPort 介面

```java
public interface ModuleSettingQueryPort {  
    Boolean findNotificationSetting(String companyId, String module);  
}
```

## Adapter 實作

```java 
@Repository  
@RequiredArgsConstructor  
public class JpaUp4ModuleSettingQueryPortAdapter implements ModuleSettingQueryPort {  
    private final SpringDataUp4ModuleSettingRepository moduleSettingRepository;  
  
    @Override  
    public Boolean findNotificationSetting(String companyId, String module) {  
        String keyValue = moduleSettingRepository.findValue(companyId, module, "IS_EIM_NOTIFICATION")  
                .orElseThrow(()  -> new RRException("找不到【開啟 Lale App 與 Lale PC 通知】之設定: " + companyId +","+ module));  
        return Boolean.valueOf(keyValue);  
    }  
}
```

## SpringData Repository

```java 
// SpringDataUp4ModuleSettingRepository
Optional<UP4ModuleSettingJpaEntity> findByKeyAndCompanyIdAndModule(String key,  String companyId, String module);

```