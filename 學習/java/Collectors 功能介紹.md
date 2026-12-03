在現代 Java 開發中，將資料集合（如 `List`）透過 **`Stream API` 的 `Collectors.toMap()` 與 `Collectors.groupingBy()` 轉換成 `Map` 是最核心的資料處理技巧**，能讓你用極具可讀性的宣告式寫法取代繁瑣的 `for` 迴圈與 `if-else`。

兩者的核心差異在於：**`toMap` 是「一對一」轉換（每個 Key 對應單一物件或值），而 `groupingBy` 是「一對多」分組（每個 Key 對應一個 `List` 或統計結果）**。

以下透過一個統一的資料模型，為你解析這兩者的用法與實戰避坑技巧：

```java
// 準備範例資料類別（Java 16+ record 語法，等同於有 getter 的不可變類別）
record Employee(String id, String name, String dept, int salary) {}

List<Employee> employees = List.of(
    new Employee("E01", "Alice", "IT", 80000),
    new Employee("E02", "Bob", "HR", 60000),
    new Employee("E03", "Charlie", "IT", 90000),
    new Employee("E04", "David", "HR", 65000)
);
```


---

1. `Collectors.toMap()`：將串流轉為「一對一」的 Map

當你需要建立一個快速查詢表（例如：用員工 ID 查員工物件，或用 ID 查薪水）時使用。

基本寫法（兩個參數）



```java
// Key 為 id，Value 為 Employee 物件本身 (Function.identity() 代表元素自己)
Map<String, Employee> empMap = employees.stream()
    .collect(Collectors.toMap(Employee::id, Function.identity()));
```



進階寫法：處理 Key 重複衝突（三個參數）

**實務上強烈建議一律加上第三個參數（Merge Function）**。如果資料來源中出現重複的 Key，兩個參數的 `toMap` 會直接拋出 `IllegalStateException: Duplicate key` 錯誤。



```java
// 情境：若出現相同的部門名稱，決定要保留「舊值 (existing)」還是「新值 (replacement)」
Map<String, String> deptLeadMap = employees.stream()
    .collect(Collectors.toMap(
        Employee::dept,                // 1. Key 映射
        Employee::name,                // 2. Value 映射
        (existing, replacement) -> existing // 3. Key 衝突時的解決策略（保留先出現的）
    ));
// 輸出: {HR=Bob, IT=Alice}
```



指定回傳的 Map 類型（四個參數）

預設回傳的是 `HashMap`。如果你希望保留原本的順序（`LinkedHashMap`）或自動依 Key 排序（`TreeMap`），可以加上第四個參數：



```java
Map<String, Integer> sortedSalaryMap = employees.stream()
    .collect(Collectors.toMap(
        Employee::name,
        Employee::salary,
        (v1, v2) -> v1,
        TreeMap::new // 指定使用 TreeMap，結果會自動按姓名 A-Z 排序
    ));
```



---

2. `Collectors.groupingBy()`：將資料依條件「分組」

當你需要把同一類別的資料聚在一起（類似 SQL 的 `GROUP BY`）時使用。

基本分組（單一參數）

預設會將同一組的元素收集成一個 `List`：



```java
// 依部門分組 -> Map<部門名稱, 該部門員工List>
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept));
// 輸出: {HR=[Bob, David], IT=[Alice, Charlie]}
```



進階分組：搭配「下游收集器（Downstream Collector）」

`groupingBy` 最強大的地方在於第二個參數，你可以對分組後的資料**直接做二次轉換或聚合統計**，而不需要再自己寫迴圈處理 `List`：

- **分組後只取特定欄位（`mapping`）**：
    
    java
    
    ```java
    // 依部門分組，但 Value 只要員工姓名，不要整個 Employee 物件
    Map<String, List<String>> namesByDept = employees.stream()
        .collect(Collectors.groupingBy(
            Employee::dept,
            Collectors.mapping(Employee::name, Collectors.toList())
        ));
    // 輸出: {HR=[Bob, David], IT=[Alice, Charlie]}
    ```
    
    
    
- **分組後計算數量（`counting`）或加總（`summingInt`）**：
    
    
    
    ```java
    // 統計各部門人數 -> Map<部門, 人數>
    Map<String, Long> countByDept = employees.stream()
        .collect(Collectors.groupingBy(Employee::dept, Collectors.counting()));
    // 輸出: {HR=2, IT=2}
    
    // 計算各部門薪資總和 -> Map<部門, 總薪資>
    Map<String, Integer> totalSalaryByDept = employees.stream()
        .collect(Collectors.groupingBy(Employee::dept, Collectors.summingInt(Employee::salary)));
    // 輸出: {HR=125000, IT=170000}
    ```
    
 
    
- **多層巢狀分組**：
    
  
    ```java
    // 先依部門分組，再依薪資是否大於 70000 分組
    Map<String, Map<Boolean, List<Employee>>> multiGroup = employees.stream()
        .collect(Collectors.groupingBy(
            Employee::dept,
            Collectors.groupingBy(e -> e.salary() > 70000)
        ));
    ```
    
    
    

---

實務上最常見的 3 個地雷與解法

1. **`toMap()` 的 Value 絕對不能為 `null`**
    - **原因**：底層呼叫了 `Map.merge()`，若 Value 為 `null` 會直接拋出 `NullPointerException`（這是 JDK 著名的設計限制）。
    - **解法**：確保資料不為 null，或在提取 Value 時給預設值（例如 `e -> e.name() != null ? e.name() : "未知"`）。
2. **`groupingBy()` 的 Key 不能為 `null`**
    - **原因**：`groupingBy` 不允許分組的 Key 算出 `null`，否則同樣會拋出 `NullPointerException: element cannot be mapped to a null key`。
    - **解法**：在進入 `groupingBy` 前先用 `.filter(e -> e.dept() != null)` 過濾掉空值，或將 `null` 轉換為 `"未分配"` 等預設字串。
3. **只需分成「符合 / 不符合」兩組時，改用 `partitioningBy()`**
    - 如果你的分組條件是布林值（`true` / `false`），使用 `Collectors.partitioningBy(e -> e.salary() > 70000)` 效能會比 `groupingBy` 更好，且保證回傳的 Map 一定同時包含 `true` 和 `false` 兩個 Key（即使其中一邊是空 List）。

如果你想繼續延伸這個主題，可以告訴我：

- 想看如何**對轉換後的 `Map` 進行排序**（例如依 Value 大小或 Key 排序後再轉回 Map）
- 想了解在資料量極大時，如何用 **`parallelStream()` 搭配 `toConcurrentMap` / `groupingByConcurrent`** 提升效能
- 手邊有**一段傳統 `for` 迴圈整理的程式碼**，想看看怎麼重構成 Stream API 寫法



