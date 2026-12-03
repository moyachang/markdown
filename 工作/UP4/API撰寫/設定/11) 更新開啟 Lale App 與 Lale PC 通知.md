###  11) 更新開啟 Lale App 與 Lale PC 通知

## Controller

```java 
// 11) 更新開啟 Lale App 與 Lale PC 通知  
@PutMapping  
@PreAuthorize("isAuthenticated()")  
public ApiResponse<Map<String, Object>> updateEimNotification(@Valid @RequestBody UpdateModuleEimNotificationRequest request){  
    var command = UpdateEimNotificationCommand.builder()  
            .companyId(request.companyId())  
            .module(request.module())  
            .isEimNotification(request.isEimNotification())  
            .build();  
    boolean result = updateEimNotificationUseCase.execute(command);  
    return ApiResponse.success(Map.of("isEimNotification", result));  
}
```
## 有 request body
#### UpdateModuleEimNotificationRequest
```java
@Builder  
public record UpdateModuleEimNotificationRequest(  
        @NotBlank(message = "設定 EIM 通知時，companyId 不能為空")  
        String companyId,  
  
        @NotBlank(message = "module 不能為空")  
        @Pattern(regexp = "^(project|meeting)$", message = "module 只能是 project 或 meeting")  
        String module,  
  
        @NotNull(message = "缺少 isEimNotification 參數")  
        @JsonDeserialize(using = StrictBooleanDeserializer.class)  
        Boolean isEimNotification  
) {  
}

```

- (一) 問了 AI 怎麼做 valid? 
	* *不能空白的*=> @NotBlank(message = "訊息")
	* *不能缺少的* =>@NotNull(message = "訊息")
	- *布林值要用 Boolean ，而不是 boolean*
	Boolean: 能區分沒傳或傳入null 與合法的 false，
	而  @NotNull 會拒絕前者，但允許 false.
	@NotBlank 不能用來驗證布林。
- (二) 命名
	- 這個是要去 update 某個設定，因此可以用 "UpdateModuleEimNoti....Request"
- (三) 如果要去檢核傳入的值，是否為 true / false? 
	-   因為測試輸入 688，還是可以過。
	  查了一下，原因是
	  *這是 Jackson 反序列化時的型別轉換：數字 688 可能先被轉成 Boolean.TRUE，之後 @NotNull 看到的是非 null 的布林值，所以驗證通過。*
		1. 需要做一個反序列化的功能。StrictBooleanDeserializer，放在 "web.deserializer"
		2. 在註解做這樣的宣告
			`@JsonDeserialize(using = StrictBooleanDeserializer.class)`
		3. 這個 json 解析的例外，會優先於 @Valid，所以，在全域的錯誤處理，要有明確的訊息的話，需要再到全域異常處理 "RRExceptionHandler" 多寫一個 *@ExceptionHandler(HttpMessageNotReadableException.class)* 如此，錯誤訊息才明確。

```java
// 做在 Web 的 package com.flowring.up.adapter.web.deserializer;
import tools.jackson.core.JsonParser;  
import tools.jackson.core.JsonToken;  
import tools.jackson.databind.DeserializationContext;  
import tools.jackson.databind.ValueDeserializer;  
  
public class StrictBooleanDeserializer extends ValueDeserializer<Boolean> {  
    @Override  
    public Boolean deserialize(  
            JsonParser parser,  
            DeserializationContext context  
    ) {  
        if (parser.currentToken() == JsonToken.VALUE_TRUE) {  
            return true;  
        }  
        if (parser.currentToken() == JsonToken.VALUE_FALSE) {  
            return false;  
        }  
  
        return (Boolean) context.handleUnexpectedToken(Boolean.class, parser);  
    }  
}
```
### UpdateEimNotificationCommand
- 把  request 換成 command 傳入 application 層使用
```java
@Builder  
public record UpdateEimNotificationCommand(  
        String companyId,  
        String module,  
        boolean isEimNotification  
) {  
}
```
## request 換成 command
因為很單純，所以直接在 controller 裡做轉換，而沒有用到 mapper
```java
var command = UpdateEimNotificationCommand.builder()  
        .companyId(request.companyId())  
        .module(request.module())  
        .isEimNotification(request.isEimNotification())  
        .build();
```

## usecase 
```java
public interface UpdateEimNotificationUseCase {  
    boolean execute(UpdateEimNotificationCommand command);  
}
```

## service
```java
@Service  
@RequiredArgsConstructor  
public class UpdateEimNotificationService implements UpdateEimNotificationUseCase {  
    private final ModuleSettingCommandPort moduleSettingCommandPort;  
  
    @Override  
    @Transactional    public boolean execute(UpdateEimNotificationCommand command) {  
        return moduleSettingCommandPort.updateEimNotificationSetting(command);  
    }  
}
```

## SpringData Repository

若不用查整個 entity，可以 @Query 方式做，而因為 entity 的 value 為 string, repository 應該先回傳 Optional<String>，再由  adapter 轉成布林。
	
```java
// companyId 也有可能是 null
@Query("""  
	select s.value        from UP4ModuleSettingJpaEntity s  
	where ((:companyId is null and s.companyId is null) or s.companyId = :companyId)        and s.module = :module        and s.key = :key        """)  
Optional<String> findValue(  
	@Param("companyId") String companyId,  
	@Param("module") String module,  
	@Param("key") String key  
);
```

## CommandPort
```java
public interface ModuleSettingCommandPort {  
    boolean updateEimNotificationSetting(UpdateEimNotificationCommand updateEimNotificationCommand);  
}
```
## adapter 
```java 
  
@Repository  
@RequiredArgsConstructor  
public class JpaUp4ModuleSettingCommandPortAdapter implements ModuleSettingCommandPort {  
    private final SpringDataUp4ModuleSettingRepository moduleSettingRepository;  
  
    @Override  
    public boolean updateEimNotificationSetting(UpdateEimNotificationCommand command) {  
        String key = "IS_EIM_NOTIFICATION";  
        boolean keyValue = command.isEimNotification();  
        UP4ModuleSettingJpaEntity  entity = moduleSettingRepository.findByKeyAndCompanyIdAndModule(key, command.companyId(), command.module())  
                .orElseThrow(() -> new RRException("找不到通知設定: companyId = " + command.companyId() + ", module = " + command.module()));  
        entity.setValue(keyValue ? "TRUE" : "FALSE");  
        moduleSettingRepository.save(entity);  
        return command.isEimNotification();  
    }  
}
```

- (1) 先查到此筆 entity，不存在丟例外。
- (2) 更新 value 值。
- (3) 把 entity 存入。
- (4) 回傳更新結果。